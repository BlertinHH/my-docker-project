# My Docker Project – Personal Portfolio Website

## 1. Project Description

This project is a simple personal portfolio website created using HTML and CSS. It introduces me, my skills, and my interests.

The website is served using Nginx inside a Docker container. Docker makes it possible to package and run the website in an isolated and portable environment.

## 2. Technologies Used

- HTML
- CSS
- Docker
- Nginx (`nginx:1.27-alpine`)

## 3. Project Structure

```text
my-docker-project/
├── Dockerfile
├── .dockerignore
├── index.html
├── style.css
├── README.md
└── screenshots/
```

## 4. Dockerfile Explanation

- `FROM nginx:1.27-alpine` – Uses a lightweight and version-tagged Nginx image as the base image.
- `COPY index.html /usr/share/nginx/html/index.html` – Copies the HTML file into the Nginx web directory.
- `COPY style.css /usr/share/nginx/html/style.css` – Copies the CSS file into the Nginx web directory.
- `EXPOSE 80` – Documents that the application uses port 80 inside the container.

## 5. Build and Run Version 1

Build the first Docker image:

```bash
docker build -t my-project:v1 .
```

Run the container:

```bash
docker run -d --name project -p 8080:80 my-project:v1
```

Open the website in your browser:

```text
http://localhost:8080
```

## 6. Build and Run Version 2

After making changes to the website, build a new image:

```bash
docker build -t my-project:v2 .
```

Stop and remove the previous container:

```bash
docker stop project
docker rm project
```

Run the updated version:

```bash
docker run -d --name project -p 8080:80 my-project:v2
```

Open `http://localhost:8080` again to verify the updated website.

## 7. Docker Verification

To check the running container:

```bash
docker ps
```

To check the available Docker images:

```bash
docker images
```

Both `my-project:v1` and `my-project:v2` should be available.

## 8. Screenshots

The `screenshots/` folder contains screenshots demonstrating:

- The website running in the browser.
- The running Docker container using `docker ps`.
- Both Docker image versions using `docker images`.

## 9. Conclusion

This project demonstrates how to create a simple website, package it into a Docker image, run it in a container, and update it by building a new image version.
