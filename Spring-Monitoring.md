# spring boot admin
monitoring:: http://codecentric.github.io/spring-boot-admin/2.0.2/#faqs
1. Create spring boot app
1. update the pom, add spring admin starter pom

`<dependency>
<groupId>de.codecentric</groupId>
<artifactId>spring-boot-admin-starter-server</artifactId>\
<version>2.0.2</version>\
</dependency>`
	
1. annotate main method
`@EnableAdminServer`
1. update properties, example
`server.servlet.context-path=/admin
server.port = 7000`

	

B) spring client
- Via Spring client
1) on your app, add spring-boot-admin-starter-client
	<dependency>
		<groupId>de.codecentric</groupId>
		<artifactId>spring-boot-admin-starter-client</artifactId>
		<version>2.0.2</version>
	</dependency>
2)update properties, example
	server.servlet.context-path=/pos-backend
	server.port = 7001
	spring.boot.admin.client.url=http://MTNB308.mitrais.com:7000/admin
	