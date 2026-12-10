FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /go-api .

FROM scratch
COPY --from=build /go-api /go-api
EXPOSE 9090
ENTRYPOINT ["/go-api"]
