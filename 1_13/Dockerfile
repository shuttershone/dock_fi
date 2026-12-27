FROM golang:latest

WORKDIR /app

ENV PATH="$PATH:/usr/local/go/bin"

ENV PATH="$PATH:$(go env GOPATH)/bin"

COPY . .

RUN go build

RUN go test ./...

EXPOSE 8080

CMD ["./server"]
