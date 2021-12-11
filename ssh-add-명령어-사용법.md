2. 키 추가
이제 생성한 키를 추가할 차례입니다.

우선 아래 명령어로 추가되어 있는 키를 확인할 수 있습니다. 추가된게 없으면 아무것도 안나올 것입니다.

$ ssh-add -l
 

아래와 같이 키를 추가합니다. 다른 이름을 가진 키를 추가할 경우에는 id_rsa 대신 원하는 파일명을 넣어주세요.

$ ssh-add -K ~/.ssh/id_rsa


-----
$ vim ~/.ssh/config


# my account abilists  
Host github.com  
HostName github.com  
User abilists  
AddKeysToAgent yes  
#UseKeychain yes  
IdentityFile ~/.ssh/id_rsa  
	
# my account minziappa  
Host github.com-minziappa  
HostName github.com   
User minziappa  
AddKeysToAgent yes   
#UseKeychain yes   
IdentityFile ~/.ssh/id_rsa2  

Pull 할때 아래와 같이  
URL : git@github.com-minziappa:minziappa/abilists_client.git  
URL : github.com-minziappa  
Repository path : minziappa/abilists_client.git  