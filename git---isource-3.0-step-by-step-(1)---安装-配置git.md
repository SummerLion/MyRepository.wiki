
1. 安装/配置git
1.1 安装git
git是一个命令行工具，当前的最新版本是Git-1.9.5-preview20141217.exe（没有外网权限的同学可以通过最下面的附件下载）。安装过程很简单，一路默认next既可。

1.2 配置git
选择开始菜单git->git bash



在弹出的命令行下面输入你的姓名和邮件地址

git config --global user.name "yourname" 
git config --global user.email "youremail@huawei.com"


生成SSH Key

ssh-keygen -t rsa -C "your_email@huawei.com"


SSH Key文件保存地址默认既可

接下来会询问是否设置密码，如果不希望以后每次push等操作是都输入密码，可以直接回车



打印如下信息，则表示创建成功



其中id_rsa是私钥文件，请妥善保管。

id_rsa.pub是公钥，需要设置到isource，后面配置isource时再讲。

2. 安装/配置TortoiseGit
        git的图形客户端很多。大家都比较熟悉TortoiseSVN，TortoiseGit与之一脉相承，这里就推荐它作为git的图形界面。

        TortoiseGit当前最新版本TortoiseGit-1.8.13.0-32bit，没有外网权限的可以到附件下载。

2.1 安装TortoiseGit
选择安装路径，其它默认既可


2.2 配置TortoiseGit
选择开始菜单TortoiseGit->Settings


在Git一页填入姓名和邮件地址，和之前命令行配置相同


配置证书，选择wincred - current Windows user，这样https方式clone的仓库也不用每次输入账号

比较工具和合并工具可以设置为自己惯用的工具，比如beyond compare



2.3 生成putty格式的SSH Key
        注：建议使用https方式，并配置证书。SSH方式访问仓库，仅供参考
        putty格式的SSH key，主要用于后续TortoiseGit使用SSH方式访问远端的git代码库。

选择开始菜单中的TortoiseGit目录下的Puttygen


弹出窗口中key的类型选择SSH-2 RSA。

因为之前安装git时已经生成了SSH key，那么这里我们应该选择Load


在弹出窗口选择之前生成的私钥文件


保存私钥点击“Save private key”，弹出窗口询问是否给私钥加密。

如果不希望每次连接时输入密码，可以选择“是"。


putty格式的公钥没有使用场景，可以不保存

3. 配置iSource 3.0
iSource 3.0登录地址http://rnd-isourceb.huawei.com/account/login，使用域账号。


进入iSoource首页后，将鼠标移动到右上角的头像上，不要点击，稍微停留一会后，在弹出菜单中选择"账号设置"


配置SSH，点击"添加公钥"按钮


将之前生成的id_rsa.pub文件的内容拷贝进来，并取上一个名字，方便管理


如通知设置等都可以按默认配置，不修改。iSource 3.0的邮箱和头像直接使用3ms的配置，这里就不再描述。


至此，git + iSource 3.0的环境搭建完毕，使用步骤且听下回分解...

