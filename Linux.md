## command
* cd : change dir
* ls : list
* rm : remove
    * -r : dir remove

* htop : resource monitoring
* ssh -L %%%%:localhost:%%%% name@000.000.000.00
    * 원격 % = 포트로 쓸 번호
* sudo : super user do
* apt-get install "program"
* gcc -o "실행파일" "소스파일" -sth

* scp remote/local file 전송
    * local --> remote
        * scp path user@ip:목적dir
    * remote --> local
        * scp user@ip: 파일dir 목적dir
    * option
        * -r : folder
        * -p : ssh port 