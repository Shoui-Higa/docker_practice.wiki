### Dockerfileのビルド方法
>`$ docker build -t image_name:tag_name Dockerfile_place`
>#### ex:Current directoryにDockerfileがある場合
>`$ docker build -t test_image:latst .`

### Dockerfileの実行
> `$ docker container run -it --rm image_name`
> #### ex
> `$ docker container ru -it --rm test_imege`

### docker run オプション
>マウント  
>`-v local path:docker path`  
>コンテナに拡張権限を付与する  
>`-privileged `

### Imageの確認
>`$ docker image ls`
