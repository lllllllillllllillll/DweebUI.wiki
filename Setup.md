## Windows & MacOS
### Bare-Metal
* Download and Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
* Download and Install [Node.js (v.20.13.1+)](https://nodejs.org/en)
* Download the latest [DweebUI.zip](https://github.com/lllllllillllllillll/DweebUI/archive/refs/heads/main.zip) 
* Extract the zip then open a terminal in the new folder.
* Enter `npm i`
* Enter `node server.js`
* Open your web browser and navigate to [localhost:8000](http://localhost:8000)

### Docker Container
* Download and Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
* `docker run -d -p 8000:8000 -v dweebui:/app/config -v /var/run/docker.sock:/var/run/docker.sock lllllllillllllillll/dweebui:v0.60`