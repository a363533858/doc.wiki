用jdk 的 keytool 生成加密文件
keytool -genkey -alias testAlias -keyalg RSA -keystore ./server.keystore

然后把证书文件放在项目的resource目录下

配置 application.property:

server.port=8080
server.ssl.key-store=classpath:server.keystore
server.ssl.key-alias=tomcat
server.ssl.enabled=true
server.ssl.key-store-password=654321
server.ssl.key-store-type=JKS

但启动会报错
java.io.IOException: Invalid keystore format

是由于项目在打包的时候对resource下的文件做了压缩处理，导致证书文件改变了。
