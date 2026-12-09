FROM python:3.14.10
WORKDIR /app
EXPOSE 8080
COPY *.py ./
COPY requirements.txt .
RUN pip install -r requirements.txt
ENV CART_HOST=cart \
    CART_PORT=8080 \
    USER_HOST=user \
    USER_PORT=8080 \
    AMQP_HOST=rabbitmq \
    AMQP_USER=roboshop \
    AMQP_PASS=roboshop123
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
