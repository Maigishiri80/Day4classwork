FROM  postgres:15-alpline 

COPY init-database.sql /dcoker-entrypoint.initdb.d/

#set enviroment variables

ENV POSTGRES_USER=nimc_user

ENV POSTGRES_DB=nimc_db

ENV POSTGRES_PASSWORD=nimc_password

EXPOSE 5432