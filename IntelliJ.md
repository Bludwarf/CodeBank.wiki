# IDE Scripting API

Pour développer des plugins ou scripter certains inspections manuelles, on utilise des scripts Groovy qui ne sont pas documentés. Il existe un blog qui explique bien comment s'en sortir ici : https://ijnspector.wordpress.com/get-started/.

## Exemples d'inspections scriptées

Méthode sans paramètre "authorization" :

```groovy
!__context__.parameters.any { it.name.equalsIgnoreCase("authorization") }
```

Plus d'infos sur les inspections scriptées : https://ijnspector.wordpress.com/2019/05/21/script-filtering/.

# Build IntelliJ vs Build Maven

IntelliJ ajoute par défaut l'option de compilation Java `-parameters`. Si on veut l'ajouter côté Maven, il faut ajouter les lignes suivantes dans le pom.xml :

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