# 개요
local 환경에서 JIB을 이용한 Dockerizing 시, 실행 OS(MAC M, windows)를 위해 필요한 설정을 가이드합니다.
```
jib {
    from {
        image = "openjdk:17-jdk-slim"
        platforms {
            platform {
                architecture = "arm64"
                os = "linux"
            }
            platform {
                architecture = "amd64"
                os = "linux"
            }
        }
    }
    to {
        image = "${project.name}:latest"
    }
    container {
        mainClass = "Entry-point class path"
        creationTime = "USE_CURRENT_TIMESTAMP"
    }
}

```