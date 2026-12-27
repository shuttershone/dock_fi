FROM ubuntu:latest

WORKDIR /usr/src/app

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
	## installs tools needed to securely fetch the NodeSource setup script
    && curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get update \
    && apt-get install -y --no-install-recommends nodejs

COPY package*.json ./

## set a PostCSS parser version override inside the image to avoid the incompatible dependency
RUN npm pkg set 'overrides.react-scripts.postcss-safe-parser=4.0.2' \
	&& npm install

COPY . .

## run React with legacy OpenSSL
RUN NODE_OPTIONS=--openssl-legacy-provider npm run build

RUN npm install -g serve

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]
