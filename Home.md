```
Welcome to the common_order wiki!

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.3.0.tar.gz

tar -zxvf elasticsearch-6.3.0.tar.gz -C /usr/local/

 创建testuser账户
adduser testuser
 修改密码
passwd testuser

然后，给testuser用户elasticsearch目录的授权。
chown -R testuser /usr/local/elasticsearch-6.3.0/

切换至elasticsearch目录，并以testuser用户运行
cd /usr/local/elasticsearch-6.3.0/

切换用户
su testuser
运行
./bin/elasticsearch -d

修改配置
切换至elasticsearch目录
cd /usr/local/elasticsearch-6.3.0/
vim ./config/elasticsearch.yml

