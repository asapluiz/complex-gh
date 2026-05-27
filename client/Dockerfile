
#stage 1 building
from node:22-alpine AS base
WORKDIR /app
COPY ./package.json /app/
RUN npm install
COPY . /app
RUN npm run build

from nginx:alpine
COPY --from=base /app/build /usr/share/nginx/html
COPY ./nginx/default.conf /etc/nginx/conf.d/default.conf
EXPOSE 3000
