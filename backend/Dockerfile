# Imagem do backend do AppBrechó (FastAPI).
# Construída pela pipeline de CI e publicada no GitHub Container Registry (ghcr.io).

FROM python:3.12-slim

# Não gerar arquivos .pyc e mostrar os logs na hora (sem buffer).
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

# Dependências primeiro: assim o Docker reaproveita esta camada
# enquanto o requirements.txt não mudar.
COPY requirements.txt .
RUN pip install -r requirements.txt

# Código da aplicação (o .dockerignore deixa de fora segredos, testes e o .venv).
COPY . .

# Não rodar como root dentro do container.
RUN useradd --create-home appuser
USER appuser

# O Render (e outros provedores) informa a porta pela variável PORT.
ENV PORT=8000
EXPOSE 8000

CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port ${PORT}"]
