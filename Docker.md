### Docker commands
**might have to add ```sudo``` before running ```docker```**
* ``` docker version ```
* ``` docker pull image_id```
* ``` docker ps``` or ```docker ps -a``` or ```docker inspect container_name``` # To list containers
* ``` docker stop container_name ```
* ``` docker rm container_name ```
* ``` docker images ```  # To see a list of downloaded images
* ``` docker run container_name ```  # To run latest
* ``` docker run container_name:4 ```  # To run version 4
* ``` docker run -d container_name ```   # To detach and run docker
* ``` docker rmi image_name_or_id ```   # To delete an image
* ``` docker run -it image_name ```   # ```i - interactive``` and ```t - pseudo terminal```
* ``` docker run -p 80:5000 kodecloud/simple-webapp```
* ``` docker run -v /opt/datadir:/var/lib/mysql mysql```   # to store data to external location (```/opt/datadir```) from docker container
* ``` docker run -e APP_COLOR=blue simple-webapp-color ```   # ```e``` stands for ```export APP_COLOR=blue``` (or setting an environment variable)
* ```docker build -t nameOfFile .```  
