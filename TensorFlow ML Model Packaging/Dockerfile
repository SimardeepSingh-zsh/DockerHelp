# Pin a TensorFlow release instead of "latest" for reproducible builds
FROM tensorflow/tensorflow:2.20.0

WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN useradd --system --uid 10001 --no-create-home appuser
USER 10001

CMD ["python", "model.py"]
EXPOSE 5000
# This Dockerfile is for a TensorFlow model packaging application. It uses the official TensorFlow Docker image as the base image. The working directory is set to /app, and the requirements.txt file is copied into the container. The pip install command installs the required Python packages without caching to reduce image size. Finally, the model.py script is executed as a non-root user when the container starts, and port 5000 is exposed for communication.
