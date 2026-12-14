# The Docker Hub jupyter/* images stopped receiving updates in 2023; the
# maintained images are published on quay.io.
FROM quay.io/jupyter/scipy-notebook

WORKDIR /home/jovyan

# Install dependencies first so code changes do not invalidate this layer
COPY --chown=${NB_UID}:${NB_GID} requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
RUN conda install --yes --file requirements.txt
RUN conda install --yes -c conda-forge -c anaconda -c defaults -c bioconda -c r bioconductor-ggplotify=0.1.0

# The image already runs as the unprivileged jovyan user
COPY --chown=${NB_UID}:${NB_GID} . .
CMD ["start-notebook.sh"]
