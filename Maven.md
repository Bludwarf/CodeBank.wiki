# Modèles de fichiers

Cf [gist](https://gist.github.com/Bludwarf/bf61244c7f691d164a9e8d6dd1c94c34)

# Options de compilation

Options à ajouter après un goal, par exemple `mvn compile`.

Compiler uniquement certains projets : 

```sh
--projects "projet1,projet2"
--also-make --also-make-dependents
```

Tester sans recompiler : 

```sh
-Dmaven.source.skip=true
-Dmaven.main.skip
```

Packager sans tester : 

```sh
-Dmaven.test.skip=true
```

Si on souhaite ajouter un paramètre (notamment `-parameters` qui conserve le nom des paramètres dans les .class compilés) : 


```xml
<project>
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <compilerArgs>
                            <arg>-parameters</arg>
                        </compilerArgs>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```
