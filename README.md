Для подключения микросервисов к общему конфигу необходимо:
* Подключить соответствующие зависимости
>		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-config</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
		</dependency>

* Настроить dependencyManagement
>       <dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring-cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>

* Настроить application.yaml
>spring:config:
import: optional:configserver:http://localhost:8091

* При необходимости загрузить настройки в https://github.com/Daniil-java/interv-config-data
