SpringPasswordEncoder
===
A simple tool to generate spring [BCryptPasswordEncoder](https://docs.spring.io/spring-security/site/docs/current/apidocs/org/springframework/security/crypto/bcrypt/BCryptPasswordEncoder.html) hashes, and also to verify existing hashes.

## Build

$ mvn package

## Usage

```bash
$ java -jar target/spring-password-0.1.0.jar
 -e : Encode password into hash (default: false)
 -v : Verify hash (default: false)
 ```
