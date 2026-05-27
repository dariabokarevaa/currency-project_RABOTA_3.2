FROM gcc:latest

WORKDIR /app

COPY . .

RUN g++ main.cpp -o currency-service

CMD ["./currency-service"]