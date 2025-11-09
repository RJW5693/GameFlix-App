Run a clean install in terminal
    mvn clean install
Build your docker image
    docker build -t gameflix-backend
Run the container
    docker run -p 8080:8080 gameflix-backend


After following the above prompts you will have acess in a web browser
@ http://localhost:8080

JDK v21