因为idea 在不同的环境（电脑、配置、目录）生成的配置文件不经相同（类似.idea ），在多人开发的时候会造成冲突，也不好合并修改，所以在开发前需要配置git 忽略这些配置文件，配置.gitgnore 如下所示：
```
HELP.md
target/
!.mvn/wrapper/maven-wrapper.jar
!**/src/main/**
!**/src/test/**

### STS ###
.apt_generated
.classpath
.factorypath
.project
.settings
.springBeans
.sts4-cache

### IntelliJ IDEA ###
.idea
*.iws
*.iml
*.ipr

### NetBeans ###
/nbproject/private/
/nbbuild/
/dist/
/nbdist/
/.nb-gradle/
build/

### VS Code ###
.vscode/


.mvn/
mvnw
mvnw.cmd
```