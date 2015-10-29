* 주요 프로퍼티

  ```xml
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<maven.compiler.source>1.6</maven.compiler.source>
		<maven.compiler.target>1.6</maven.compiler.target>		
	</properties>
  ```
* Plugins
  * maven-assembly-plugin

       ```xml
        <plugin>
	        <artifactId>maven-assembly-plugin</artifactId>
	        <version>2.4</version>
	        <executions>
		        <execution>
			        <phase>package</phase>
			        <goals>
				        <goal>assembly</goal>
			        </goals>
			        <configuration>
				        <finalName>svn-releaser-with-sparrow</finalName>
				        <outputDirectory>${project.basedir}/dist</outputDirectory>
				        <appendAssemblyId>false</appendAssemblyId>
				        <archive>
					        <manifest>
						        <mainClass>com.melon.scm.svn.Main</mainClass>
					        </manifest>
				        </archive>
				        <descriptorRefs>
					        <descriptorRef>jar-with-dependencies</descriptorRef>
				        </descriptorRefs>
			        </configuration>
		        </execution>
	        </executions>
        </plugin>
        ```
  * maven-dependency-plugin

       ```xml
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-dependency-plugin</artifactId>
            <executions>
                <execution>
                    <id>copy-dependencies</id>
                    <phase>package</phase>
                    <goals>
                        <goal>copy-dependencies</goal>
                    </goals>
                    <configuration>
                        <outputDirectory>${project.build.directory}/lib</outputDirectory>
                        <overWriteIfNewer>true</overWriteIfNewer>
                    </configuration>
                </execution>
            </executions>
        </plugin>
        ```