FROM python:3.13-slim

WORKDIR /app
COPY app/requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY app/app.py ./

ENV PORT=8000 \
    GREETING="Hello, Docker!" \
    STORAGE=sqlite \
    DATA_FILE=/data/counter.db \
    PYTHONUNBUFFERED=1

RUN mkdir -p /data

EXPOSE 8000
CMD ["python", "app.py"]

