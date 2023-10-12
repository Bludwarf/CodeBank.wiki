# Modèles de fichiers

Cf [gist](https://gist.github.com/Bludwarf/bf61244c7f691d164a9e8d6dd1c94c34)

# Phases

Cf. [documentation](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#default-lifecycle)

# Préciser la version de Java

Dans le pom.xml (si le projet utilise `spring-boot-starter-parent` les propriétés `maven.compiler.*` sont déjà définies) :

```xml
<project>
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <source>${maven.compiler.source}</source>
                        <target>${maven.compiler.target}</target>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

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

# Langue utilisée

Il semble que la seule méthode qui fonctionne est de passer par la variable d'environnement : 

```sh
export MAVEN_OPTS="-Duser.language=fr -Duser.country=FR -Duser.variant=FR -Dfile.encoding=UTF-8"
```

Pour les tests lancés par maven (surefire), modifier le pom.xml ainsi :

```xml
<project>
    <build>
        <pluginManagement>
            <plugins>
                <!-- Configuration des tests lancés par maven -->
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <configuration>
                        <argLine>-Duser.language=fr -Duser.region=FR</argLine>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>

```