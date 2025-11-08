FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
# copy whole app then pick build output (works for build/ or dist/)
COPY --from=build /app /tmp/app
RUN if [ -d /tmp/app/build ]; then cp -r /tmp/app/build/* /usr/share/nginx/html/; \
    elif [ -d /tmp/app/dist ]; then cp -r /tmp/app/dist/* /usr/share/nginx/html/; \
    else echo "No build output (build or dist not found)"; exit 1; fi
EXPOSE 80
CMD ["nginx","-g","daemon off;"]
