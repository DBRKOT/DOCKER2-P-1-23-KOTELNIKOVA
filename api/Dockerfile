FROM node:alpine

WORKDIR /time-app

COPY package*.json .
#*любое продолжение

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "run", "dev" ]

