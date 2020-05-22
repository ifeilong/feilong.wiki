`feilong-core` jar 引用方式提供以下方式:

1. 如果你是直接引用jar到项目的话,你可以直接在 [仓库](https://github.com/venusdrogon/feilong-platform/tree/repository/com/feilong/platform/feilong-core "仓库") 浏览下载 
1. 如果你使用 `maven`, 您可以通过以下方式来配置 `pom.xml`:

	```XML
		<project>
			....
			<properties>
				<version.feilong-platform>2.1.0</version.feilong-platform>
				....
			</properties>
			....
			<repositories>
				<repository>
					<id>feilong-repository</id>
					<url>https://raw.github.com/venusdrogon/feilong-platform/repository</url>
				</repository>
			</repositories>
			....
			<dependencies>
				....
				<dependency>
					<groupId>com.feilong.platform</groupId>
					<artifactId>feilong-core</artifactId>
					<version>${version.feilong-platform}</version>
				</dependency>
				....
			</dependencies>
			....
		</project>
	```