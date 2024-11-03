# Supported Versions
SpringMultiRabbit follows SpringBoot [Support Policy](https://github.com/spring-projects/spring-boot/wiki/Supported-Versions#spring-boot-support-policy).

# Releases
The following Spring MultiRabbit releases are available:

## Supported Releases
* `3.3.x`
* `3.2.x`
* `3.1.x`
* `3.0.x`
* `2.7.x`
* `2.6.x`

## End of Life Releases
* `2.5.x`
* `2.4.x`
* `2.3.x`
* `2.2.x`
* `2.1.x`
* `2.0.x`
* `1.5.x`

# Compatibility
Spring MultiRabbit depend on the following libraries from **Spring**:
* `org.springframework.boot:spring-boot-autoconfigure`
* `org.springframework.amqp:spring-rabbit`

However, the different versions of these libraries might imply in incompatibilities with **spring-multirabbit**. Bellow the table of compatibilities of **spring-multirabbit** with its **Spring** dependencies:

spring-multirabbit | spring-boot-starter-amqp | spring-rabbit | jdk |
| ----- | --------------- | ---------------- | --- |
| 3.3.1 | [3.3.0, 3.3.5]  | [3.1.5, 3.1.7]   | 17  |
| 3.2.1 | [3.2.0, 3.2.11] | [3.1.0, 3.1.7]   | 17  |
| 3.1.7 | [3.1.6, 3.1.13] | [3.0.10, 3.0.14] | 17  |
| 3.1.0 | [3.1.0, 3.1.5]  | [3.0.4, 3.0.10]  | 17  |
| 3.0.2 | [3.0.0, 3.0.13] | [3.0.0, 3.0.10]  | 17  |
| 2.7.4 | [2.7.0, 2.7.18] | [2.4.5, 2.4.17]  | 1.8 |
| 2.6.3 | [2.6.0, 2.6.15] | [2.4.0, 2.4.12]  | 1.8 |


## Legacy SpringBoot Compatibility

spring-multirabbit    | spring-boot-starter-amqp | spring-rabbit   |
| ------------------- | ------------------------ | --------------- |
| 2.5.0 | [2.5.0, 2.5.13]  | [2.3.7, 2.3.16] |
| 2.4.0 | [2.4.0, 2.4.13]  | [2.3.1, 2.3.12] |
| 2.3.0 | [2.3.0, 2.3.9]  | [2.2.6, 2.2.15] |
| 2.2.2 | [2.2.0, 2.2.13]  | [2.2.0, 2.2.14]  |
| 2.2.1 | [2.2.0, 2.2.12]  | [2.2.0, 2.2.13]  |
| 2.2.0 | [2.2.0, 2.2.4]  | [2.2.0, 2.2.4]  |
| 2.1.5, 2.1.6, 2.1.7 | [2.1.0, 2.1.18]          | [2.1.0, 2.1.17] |
| 2.1.4 | [2.1.4, 2.1.12] | [2.1.5, 2.1.13] | 1.8 |
| 2.1.0 | [2.1.0, 2.1.3]  | [2.1.0, 2.1.4]  | 1.8 |
| 2.0.1 | [2.0.1, 2.0.9]          | [2.0.3, 2.0.12] |
| 2.0.0 | 2.0.0                   | 2.0.2           |
| 1.5.5 | [1.5.2, 1.5.20]         | [1.7.1, 1.7.13] |
|       | ✖️ 1.5.1 (not supported) | 1.7.0           |
|       | ✖️ 1.5.0 (not supported) | 1.7.0           |