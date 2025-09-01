FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8080
ENV OTEL_TRACES_EXPORTER=otlp
CMD ["gunicorn", "-b", "0.0.0.0:8080", "app:app"]
