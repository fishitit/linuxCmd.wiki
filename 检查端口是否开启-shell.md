#/bin/sh
time=$(date "+%Y%m%d-%H:%M:%S")
num=`netstat -ln |grep 443|wc -l`
if [ $num -eq 1 ]
then
      echo $time ':check ok'   >> /root/run.log
else
      echo $time ':check fail' >> /root/run.log
fi