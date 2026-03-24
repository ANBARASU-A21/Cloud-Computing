FROM --platform=linux/amd64 python:3.7.16-bullseye

WORKDIR /opt

RUN apt-get update && apt-get install -y \
    git gcc build-essential libffi-dev libssl-dev ca-certificates \
    && update-ca-certificates

RUN git clone https://github.com/zhebrak/raftos.git

WORKDIR /opt/raftos

RUN sed -i 's/cryptography==1.5.3/cryptography==3.3.2/' requirements.txt

RUN pip install --upgrade pip --trusted-host pypi.org --trusted-host files.pythonhosted.org

RUN pip install --no-cache-dir . --trusted-host pypi.org --trusted-host files.pythonhosted.org

WORKDIR /app

COPY . .

CMD ["python", "node.py"]