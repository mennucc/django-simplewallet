FROM python:3
ENV PYTHONUNBUFFERED=1
WORKDIR /src
ADD ./requirements.txt /src/requirements.txt
RUN pip3 install -r requirements.txt
COPY . /src/
RUN pass=$(dd count=1 if=/dev/random 2>/dev/null | base64 | head -c 32) && echo "root:${pass}" |  chpasswd
RUN groupadd  thegroup &&  useradd -r -g thegroup theuser
USER theuser
