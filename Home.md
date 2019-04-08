Welcome to the Spring-Security-oauth2 wiki!
# Introduce

This is an example of spring security OAuth2 authorization that includes asymmetric encryption, JWT, and more.

I'm going to show you how to configure it and how it works. Okay

# Requirements
* JDK8
* Spring Framework4.0.8+ (optional, with annotation support)
* Spring Boot1.1.9+ (optional)

# Running

1. Import SQL at: https://github.com/yahyaoo/Spring-Security-oauth2/blob/master/schema.sql
1. Modify server-authorized [application.yml](https://github.com/yahyaoo/Spring-Security-oauth2/blob/master/spring-security-sso-auth-server/src/main/resources/application.yml) file.Modify the datasource url to your mysql database address.
1. Modify [client1](https://github.com/yahyaoo/Spring-Security-oauth2/blob/master/spring-security-sso-ui/src/main/resources/application.yml) and [client2](https://github.com/yahyaoo/Spring-Security-oauth2/blob/master/spring-security-sso-ui-2/src/main/resources/application.yml) application.yml.Modify the IP address of oauth2 authorized server respectively
1. running....

# Documents

1. [Key pair management](https://github.com/yahyaoo/Spring-Security-oauth2/wiki/Custom-Keypair)