# Jenkins LTS + Ansible + плагины (Pipeline, Ansible, Git, JCasC)
FROM jenkins/jenkins:lts-jdk21
USER root

# Python и Ansible ставим в отдельное виртуальное окружение /opt/ansible
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       python3 python3-venv openssh-client git \
    && rm -rf /var/lib/apt/lists/* \
    && python3 -m venv /opt/ansible \
    && /opt/ansible/bin/pip install --no-cache-dir "ansible-core==2.17.2"

ENV PATH="/opt/ansible/bin:${PATH}"
USER jenkins

# Плагины ставятся при сборке образа; мастер настройки отключён:
# пользователь, SSH-ключ ноды и джоба задаются файлом casc.yaml
COPY --chown=jenkins:jenkins plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

COPY --chown=jenkins:jenkins casc.yaml /usr/share/jenkins/ref/casc.yaml
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false" \
    CASC_JENKINS_CONFIG=/usr/share/jenkins/ref/casc.yaml
