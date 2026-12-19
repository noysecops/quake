FROM python:3.12-alpine AS builder
WORKDIR /app
COPY /app/requirements.txt /app/
RUN pip install --no-cache-dir --prefix=/install -r /app/requirements.txt

# STAGE 2: Final Image
FROM python:3.12-alpine
WORKDIR /app
COPY --from=builder /install /usr/local
COPY *  /app
CMD ["python", "/app/app.py"]

