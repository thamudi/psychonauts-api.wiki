Currently there is no stand-alone API. The idea from the website is to have a stylized API documentation.

To use the API, you can either run it locally or using Docker.

## Docker 🐳

The project comes with a [Dockerfile](https://github.com/thamudi/psychonauts-api/blob/main/Dockerfile) that you can build and run.

You can run the docker in multiple ways, the easits is to run the docker-compose.yml

### Steps to run 🏃‍♂️

1. Clone the repo. 
```bash
git clone https://github.com/thamudi/psychonauts-api.git
```
2. `cd` into the project and run `docker-compose up` 
4. Thats it 😳

## Locally 🏠🧑‍💻

**Note:** In order to serve the data from the api you will need to:
1. Download my collection from [here](https://github.com/thamudi/psychonauts-api/blob/main/mongo-seed/collections).
2. Import the collection into your mongo db, check my [import.sh](https://github.com/thamudi/psychonauts-api/blob/main/mongo-seed/import.sh) script. 


3. Clone the repo. 
```bash
git clone https://github.com/thamudi/psychonauts-api.git
```
4. `cd` into the project and update the environmental variables file.
```env
NUXT_PUBLIC_SITE_URL='http://localhost:3000' # used for specifying the domain for the API in the site.
MONGODB_URI='mongodb://localhost:27017/'' # Your mongo DB URL 
```
5. Install decencies
```bash 
yarn install
or 
npm install
```
6. run the project
```
yarn dev
or
npm run dev
```
7. Profit! 👾