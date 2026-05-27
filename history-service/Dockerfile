FROM gcc:latest

WORKDIR /app

COPY . .

RUN g++ main.cpp -o history-service

CMD ["./history-service"]