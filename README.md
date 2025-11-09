# licitacoes-bot
procurar licitaçoes no estado de roraima
"""
Robô de busca de licitações (Roraima) + envio diário por E-MAIL com anexo em PDF
Arquivo: licitacoes_bot_email_pdf.py
Descrição: busca editais, filtra por palavras-chave e envia relatório diário
com resumo + anexo em PDF às 19h.

Dependências (requirements.txt):
requests
beautifulsoup4
pandas
python-dotenv
apscheduler
lxml
reportlab
"""

import os
import re
import json
import sqlite3
from datetime import datetime
from typing import List, Dict
import requests
from bs4 import BeautifulSoup
import pandas as pd
from dotenv import load_dotenv
from apscheduler.schedulers.blocking import BlockingScheduler
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.application import MIMEApplication
from reportlab.lib.pagesizes import A4
from reportlab.pdfgen import canvas
from reportlab.lib.units import cm

# Carrega .env
load_dotenv()

SMTP_SERVER = os.getenv('SMTP_SERVER', 'smtp.gmail.com')
SMTP_PORT = int(os.getenv('SMTP_PORT', 587))
EMAIL_USER = os.getenv('EMAIL_USER')
EMAIL_PASS = os.getenv('EMAIL_PASS')
TARGET_EMAIL = os.getenv('TARGET_EMAIL')
DB_PATH = os.getenv('DB_PATH', 'licitacoes.db')
TIMEZONE = os.getenv('TZ', 'America/Boa_Vista')
KEYWORDS_RAW = os.getenv('KEYWORDS', '')
KEYWORDS = [k.strip().lower() for k in KEYWORDS_RAW.split(',') if k.strip()]
SOURCES_JSON = os.getenv('SOURCES_JSON', 'sources.json')

# === Banco de dados ===
def init_db(path=DB_PATH):
    conn = sqlite3.connect(path)
    c = conn.cursor()
    c.execute('''
        CREATE TABLE IF NOT EXISTS licitacoes (
            id TEXT PRIMARY KEY,
            titulo TEXT,
            link TEXT,
            fonte TEXT,
            encontrado_em TEXT
        )
    ''')
    conn.commit()
    return conn

conn = init_db()

def normalize_text(t: str) -> str:
    return re.sub(r'\s+', ' ', t.strip().lower())

def contains_keyword(text: str, keywords: List[str]) -> bool:
    t = normalize_text(text)
    for k in keywords:
        if k in t:
            return True
    return False

def scrape_generic_list_page(url: str, fonte: str, selectors: Dict) -> List[Dict]:
    try:
        resp = requests.get(url, timeout=15)
        resp.raise_for_status()
    except Exception as e:
        print(f"Erro ao acessar {url}: {e}")
        return []

    soup = BeautifulSoup(resp.content, 'lxml')
    items = soup.select(selectors.get('item'))
    resultados = []

    for it in items:
        try:
            title_el = it.select_one(selectors.get('title'))
            title = title_el.get_text(separator=' ', strip=True) if title_el else ''
            link_el = it.select_one(selectors.get('link'))
            link = link_el['href'] if link_el and link_el.has_attr('href') else ''
            if link and link.startswith('/'):
                from urllib.parse import urljoin
                link = urljoin(url, link)
            unique_id = str(hash((title, link, fonte)))

            resultados.append({
                'id': unique_id,
                'titulo': title,
                'link': link,
                'fonte': fonte,
                'trecho': title
            })
        except Exception as e:
            print(f"Erro ao processar item em {url}: {e}")
            continue

    return resultados

def load_sources(path=SOURCES_JSON) -> List[Dict]:
    if os.path.exists(path):
        with open(path, 'r', encoding='utf-8') as f:
            return json.load(f)
    exemplo = [
        {"url": "https://imprensaoficial.rr.gov.br/busca", "fonte": "Diário Oficial RR", "selectors": {"item":".search-result .result-item","title":".result-title","link":"a"}},
        {"url": "https://www.pncp.gov.br/busca", "fonte": "PNCP", "selectors": {"item":".licitacao","title":".licit-title","link":"a.link-licitacao"}}
    ]
    with open(path, 'w', encoding='utf-8') as f:
        json.dump(exemplo, f, indent=2, ensure_ascii=False)
    return exemplo

def salvar_if_novo(reg: Dict, conn: sqlite3.Connection) -> bool:
    c = conn.cursor()
    try:
        c.execute('INSERT INTO licitacoes (id, titulo, link, fonte, encontrado_em) VALUES (?, ?, ?, ?, ?)',
                  (reg['id'], reg['titulo'], reg['link'], reg['fonte'], datetime.now().isoformat()))
        conn.commit()
        return True
    except sqlite3.IntegrityError:
        return False

# === PDF ===
def gerar_pdf(found: List[Dict], nome_arquivo: str):
    c = canvas.Canvas(nome_arquivo, pagesize=A4)
    width, height = A4
    c.setTitle("Relatório Diário de Licitações")

    c.setFont("Helvetica-Bold", 14)
    c.drawString(2*cm, height - 2*cm, f"Relatório Diário de Licitações — {datetime.now().strftime('%d/%m/%Y')}")
    c.setFont("Helvetica", 10)

    y = height - 3*cm
    if not found:
        c.drawString(2*cm, y, "Sem novas licitações relevantes hoje.")
    else:
        for r in found:
            texto = f"• {r['titulo']}\n  Fonte: {r['fonte']}\n  Link: {r['link']}"
            for linha in texto.split('\n'):
                c.drawString(2*cm, y, linha)
                y -= 0.6*cm
                if y < 2*cm:
                    c.showPage()
                    c.setFont("Helvetica", 10)
                    y = height - 2*cm

    c.save()
    return nome_arquivo

# === Envio de email ===
def send_email(subject: str, body: str, to_email: str, anexos: List[str] = None) -> bool:
    msg = MIMEMultipart()
    msg['From'] = EMAIL_USER
    msg['To'] = to_email
    msg['Subject'] = subject
    msg.attach(MIMEText(body, 'plain'))

    anexos = anexos or []
    for arquivo in anexos:
        try:
            with open(arquivo, 'rb') as f:
                part = MIMEApplication(f.read(), Name=os.path.basename(arquivo))
            part['Content-Disposition'] = f'attachment; filename="{os.path.basename(arquivo)}"'
            msg.attach(part)
        except Exception as e:
            print(f"Erro ao anexar {arquivo}: {e}")

    try:
        with smtplib.SMTP(SMTP_SERVER, SMTP_PORT) as server:
            server.starttls()
            server.login(EMAIL_USER, EMAIL_PASS)
            server.send_message(msg)
        print(f"Email enviado com sucesso para {to_email}")
        return True
    except Exception as e:
        print(f"Erro ao enviar email: {e}")
        return False

def format_message(found: List[Dict]) -> str:
    if not found:
        return f"Sem novas licitações relevantes hoje ({datetime.now().strftime('%d/%m/%Y')})."

    parts = [f"Relatório diário de licitações — {datetime.now().strftime('%d/%m/%Y')}"]
    for r in found:
        parts.append(f"🔸 {r['titulo']}\nFonte: {r['fonte']}\nLink: {r['link']}")
    return "\n\n".join(parts)

def verificar_licitacoes():
    print(f"Iniciando verificação: {datetime.now().isoformat()}")
    sources = load_sources()
    encontrados = []

    for s in sources:
        url = s.get('url')
        fonte = s.get('fonte', url)
        selectors = s.get('selectors', {})
        try:
            resultados = scrape_generic_list_page(url, fonte, selectors)
        except Exception as e:
            print(f"Erro ao buscar {fonte}: {e}")
            resultados = []

        for item in resultados:
            if KEYWORDS and not contains_keyword(item.get('trecho', '') + ' ' + item.get('titulo', ''), KEYWORDS):
                continue
            novo = salvar_if_novo(item, conn)
            if novo:
                encontrados.append(item)

    mensagem = format_message(encontrados)
    pdf_path = gerar_pdf(encontrados, f"relatorio_licitacoes_{datetime.now().strftime('%Y%m%d')}.pdf")
    send_email('Relatório Diário de Licitações', mensagem, TARGET_EMAIL, anexos=[pdf_path])
    print(f"Verificação concluída. Novos: {len(encontrados)}")

if __name__ == '__main__':
    verificar_licitacoes()
    scheduler = BlockingScheduler(timezone=TIMEZONE)
    scheduler.add_job(verificar_licitacoes, 'cron', hour=19, minute=0)
    print("Agendado: execução diária às 19:00 (server timezone). Rodando scheduler...")
    try:
        scheduler.start()
    except (KeyboardInterrupt, SystemExit):
        print('Scheduler parado pelo usuário.')
