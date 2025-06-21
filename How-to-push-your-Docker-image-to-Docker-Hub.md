# To push your Docker image to **Docker Hub**, follow these steps:

[![image](https://github.com/user-attachments/assets/67a58058-6b4c-464e-bcd3-bf343ca10bf1)](https://hub.docker.com/r/imvickykumar999/flask-admin)

### 1. **Log in to Docker Hub**

Before you can push the image, you'll need to log in to Docker Hub from your terminal. Run the following command and enter your Docker Hub credentials:

```bash
docker login
```

If you don't have an account on Docker Hub, you can create one [here](https://hub.docker.com/).

### 2. **Tag the Image**

After building the Docker image, you need to tag it properly to match your Docker Hub repository. The general format for tagging an image is:

```bash
docker tag <image_name>:<tag> <your_dockerhub_username>/<repository_name>:<tag>
```

For example, if your Docker image is named `flask-admin-app` and you want to push it to your Docker Hub repository `imvickykumar999/flask-admin`, tag the image like this:

```bash
docker tag flask-admin-app:latest imvickykumar999/flask-admin:latest
```

Make sure to replace `imvickykumar999` with your actual Docker Hub username.

### 3. **Push the Image**

Once the image is tagged correctly, you can push it to Docker Hub with the following command:

```bash
docker push imvickykumar999/flask-admin:latest
```

This will upload the image to Docker Hub, and the `flask-admin` repository will be created (if it doesn't already exist).

### 4. **Verify on Docker Hub**

After the image is pushed, you can visit your [Docker Hub](https://hub.docker.com/) profile and verify that the image has been successfully uploaded:

* Go to [Docker Hub](https://hub.docker.com/).
* Navigate to your profile and check the `flask-admin` repository.

### Summary:

1. **Login** to Docker Hub with `docker login`.
2. **Tag** your image with `docker tag flask-admin-app:latest imvickykumar999/flask-admin:latest`.
3. **Push** the image with `docker push imvickykumar999/flask-admin:latest`.
4. Verify the image on Docker Hub.
