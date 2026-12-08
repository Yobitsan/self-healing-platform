FROM stefanprodan/podinfo:latest
WORKDIR /home/app
ARG ARG1
ENV arg1=$ARG1
ENTRYPOINT ["sh","-c","cmd=\"$1\";if [ \"${cmd}\" = \"./podinfo\" ];then shift;else cmd=\"./podinfo\";fi;exec \"$cmd\" --ui-color=${arg1} \"$@\"","--"]
CMD ["./podinfo"]

