Hi folks ,

Please find below steps for configuring ConfigServer in your local system :

1)	Create a gradle or maven project for storing properties(*.properties or *.yml) file like esp-properties .
2)	Create a gradle or maven project i.e ConfigServer :
i)	Add these dependencies into build.gradle or pom.xml
                                                compile("org.springframework.cloud:spring-cloud-config-server:1.0.2.RELEASE")
                                                compile("org.springframework.boot:spring-boot-starter-security")
												compile("org.springframework.boot:spring-boot-starter-actuator")
ii)	Create a Java class file which have main method and just below annotations :

@Configuration
@EnableAutoConfiguration
@EnableConfigServer
iii)	For encryption/decryption we need to modify JRE so inside JRE/lib/security/ there is 2 jars i.e. US_export_policy.jar and local_policy.jar which have limited strength so we have to change limited strength to Unlimited Strength.
iv)	For Unlimited Strength follow below steps :
1)	Download Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files based on your JRE version .URL for Java 8
Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html
2)	Now rename or delete US_export_policy.jar and local_policy.jar jar files from jre/lib/ security/ and unzip Unlimited Strength Jurisdiction Policy Files which you have downloaded .
3)	At the end just bind modified JRE with your project.

4)	Add below lines into application.properties or application.yml
server.port= 8888(Port Number)
spring.cloud.config.server.git.uri={git url of your project}
security.user.password=***** -- need to login in configServer
security.user.name=***** -- need to login in configServer
5)	Just add ENCRYPT_KEY into your project Environment i.e ENCRYPT_KEY=key/encryptedkey your choice .
v)	Now you will be able to encrypt and decrypt your password .