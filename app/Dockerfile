FROM stefanprodan/podinfo:latest
WORKDIR /home/app
ARG ARG1
ENV arg1=$ARG1
ENTRYPOINT ["sh","-c","cmd=\"$1\";shift;exec \"$cmd\" --ui-color=${arg1} \"$@\"","--"]
CMD ["./podinfo"]

