FROM python:3.13-slim

ENV PORT=8080
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY main.py .

CMD ["sh", "-c", "exec functions-framework --target=hello_world --host=0.0.0.0 --port=${PORT}"]
