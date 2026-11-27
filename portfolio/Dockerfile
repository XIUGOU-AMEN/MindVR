FROM node:20-alpine

WORKDIR /app

COPY . .

ENV PORT=3001
ENV MINDVR_API=http://backend:8000
ENV XL_DATA_DIR=/app/data

RUN mkdir -p /app/data

EXPOSE 3001

CMD ["node", "server.js"]