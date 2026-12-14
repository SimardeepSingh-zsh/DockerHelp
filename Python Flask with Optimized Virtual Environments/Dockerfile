FROM python:3.12-slim

WORKDIR /app

# /bin/sh has no "source", so the old "source venv/bin/activate" broke the
# build. Putting the venv first on PATH activates it for every later step.
ENV VIRTUAL_ENV=/opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN python -m venv "$VIRTUAL_ENV"

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN useradd --system --uid 10001 --no-create-home appuser
USER 10001

CMD ["python", "app.py"]
EXPOSE 5000
# This Dockerfile creates a lightweight Python environment using the slim variant of the Python image. It sets up a virtual environment, installs dependencies, and runs a Flask application.
