
**Section I**

1. Fork the repository into your GitHub account: [dock-http](https://github.com/karlkarl281995/dock-http).

2. Clone the repository into your local environment:
    
    git clone https://github.com/karlkarl281995/dock-http.git

[[https://github.com/USERNAME/REPOSITORY/blob/main/img/octocat.png|alt=octocat]]

dock-http w: pictures/git clone.png


https://github.com/karlkarl281995/dock-http/blob/main/img/localhost,90.png
    

3. Change directory to `dock-http`:
    
    cd dock-http
 

4. Ensure you only have a `README.md` file both locally and in the remote repository.

**Section II**

1. Download Docker Desktop from [here](https://docs.docker.com/desktop/install/mac-install/). Choose Docker Desktop for Mac with an Intel chip.

2. After setting up Docker Desktop, open Terminal and sign in:
 
   docker login <username>
   

3. Check Docker version:

    docker -v
    

4. Create a Dockerfile:
    
    vi Dockerfile
   

    Paste the following content:
    
    FROM httpd:2.4
    COPY . /usr/local/apache2/htdocs/
   

    Save and exit (`:wq!`).

**Section III**

7. Build the Docker image:
   
    docker build -t dock-http:v1 .
   

8. Check if the image is created:
  
    docker images
    

9. Run the Docker container:
   
    docker run -d --rm --name karlvalcourtweb -p 90:80 dock-http:v1


    Alternatively, you can start the container using Docker Desktop.

10. Access the web server in your browser:
    - Type `localhost:90` in the address bar.
    - Or check the ports section in Docker Desktop.

11. Congratulations! You have successfully deployed your Apache Webserver using Docker. 

Feel free to let me know if you need further adjustments or have any other requests!