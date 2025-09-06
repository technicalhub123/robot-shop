FROM mongo:4.4

COPY catalogue.js /docker-entrypoint-initdb.d/
COPY users.js /docker-entrypoint-initdb.d/

CMD ["mongod"]
