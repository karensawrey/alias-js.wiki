# How to build Alias-js
The two main ways to build **Alias-js** implementation project are outlined below.

## Clone and build

To install the **Alias-js** project with all the dependencies to your host system, clone  
the project to your host system: 

```bash
git clone --recursive https://github.com/progressive-identity/alias-js
cd alias-js
```
Done!  

## Build using Docker

If you do not want to install any dependencies to your host system  
together with **Alias-js**, you can use the Docker image  
to build the project:

### Step 1: build the Docker image to build the project
```bash
make build-docker-builder
```  
### Step 2: build the project
```bash
make build-inside-docker
```    
Done!

## Next step
After building the the **Alias-js** project, you can:  
* Develop a client  
* Install and run authorization server
<!--- add links in the actual repo--->
