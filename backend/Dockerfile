# Imagem do backend do AppBrechó (FastAPI).
# Construída pela pipeline de CI e publicada no GitHub Container Registry (ghcr.io).

FROM python:3.12-slim

# Não gerar arquivos .pyc e mostrar os logs na hora (sem buffer).
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

# Dependências
COPY requirements.txt .
RUN pip install -r requirements.txt

# Código da aplicação (o .dockerignore deixa de fora segredos, testes e o .venv).
COPY . .

RUN useradd --create-home appuser
USER appuser

ENV PORT=8000
EXPOSE 8000

CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port ${PORT}"]
