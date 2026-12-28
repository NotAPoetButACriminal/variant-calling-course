# A plain Ubuntu terminal with a normal user, like a fresh installation.
#
# Build:   docker build -t variant-course docker/
# Start:   docker run -it --name variant-course --hostname ubuntu \
#            -e TERM=xterm-256color -v variant-course-home:/home/student \
#            variant-course
# Return:  docker start -ai variant-course
#
# git and less are left out on purpose: we install them in video 1.

FROM ubuntu:24.04

RUN apt-get update \
 && apt-get install -y --no-install-recommends sudo \
 && rm -rf /var/lib/apt/lists/*

# Local practice container only: the password is "student"
RUN useradd --create-home --shell /bin/bash --groups sudo student \
 && echo "student:student" | chpasswd

USER student
WORKDIR /home/student
RUN mkdir Documents Downloads

CMD ["bash"]
