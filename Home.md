Welcome to the cyberthreat wiki!
# 1.Introduce
网络空间威胁涉及到的相关概念，定义，属性，包括环境、用户、活动的定义描述和实际例子，用于对网络威胁进行框架转换和产品测试  

# 2.Cyberspace
网络空间：是一个在物理层基于有线或无线传输网络，信息层基于信息流动、发送、接收、处理、使用的完整性、可用性、可靠性、有效性、私密性，认知层基于信息语义分析、态势感知的一致性、真实性、正确性、共享性，群集层基于族群价值观、地缘结构、政治架构、文化同源、人生观、世界观等贴近度形成的集团意识组构而成的多维度、多层次、一体化的复合空间。  

Cyberspace: It is a wired or wireless transmission network at the physical layer. The information layer is based on the integrity, availability, reliability, validity and privacy of information flow, transmission, reception, processing and use. The cognitive layer is based on information semantic analysis. Situational perception consistency, authenticity, correctness, and sharing. The cluster layer is based on the group consciousness formed by the closeness of ethnic groups, geography structure, political structure, cultural homology, outlook on life, and world outlook. Multi-level, integrated composite space

# 3.Event
## 3.1.define：
**event**– an action directed at a target which is intended to result in a change of state (status) of the target  

**action**– a step taken by a user or process in order to achieve a result [IEEE96:11], such as to probe, scan, flood, authenticate, bypass, spoof, read, copy, steal, modify, or delete.  

**target**– a computer or network logical entity (account, process, or data) or physical entity (component, computer, network or internetwork).   

## 3.2.	角色
正常网络用户 User
攻击者      Attacker
防御者      defender
网络运营    ISP
## 3.3.	action

	正常网络节点活动
访问     **access** –establish logical or physical communication or contact  
身份验证 **authenticate** –to prove or serve to prove to be real, true, or genuine  
登录 **login**退出的相反行为，指向需要表明操作身份的电脑系统内输入自己的身份证明（用户名或帐号）和个人专有证明（密码）并提交给系统，以便系统登记此行为并提供相应的服务和操作权限  
下载download、  
控制 control  
scan – access a set of targets sequentially in order to identify which targets have a specific characteristic  

	攻击者设施之间
登录、上传、转发

	攻击者与受攻击

	安全人员活动
漏洞扫描、修补、木马查杀、防火墙拦截


## 3.4.	Target目标
**account**– a domain of user access on a computer or network which is controlled according to a record of information which contains the user’s account name, password and use restrictions.   
**process**– a program in execution, consisting of the executable program, the program’s data and stack, its program counter, stack pointer and other registers, and all other information needed to execute the program [Tan92:12, IEEE96:822].   
**data**– representations of facts, concepts, or instructions in a manner suitable for communication, interpretation, or processing by humans or by automatic means [IEEE96:250]. Data can be in the form of files in a computer’s volatile or non-volatile memory, or in a data storage device, or in the form of data in transit across a transmission medium. component – one of the parts that make up a computer or network [IEEE96:189].   
**computer**– A device that consists of one or more associated components, including processing units and peripheral units, that is controlled by internally stored programs, and that can perform substantial computations, including numerous arithmetic operations, or logic operations, without human intervention during execution. Note: May be stand alone, or may consist of several interconnected units [IEEE96:192].   
**network**– an interconnected or interrelated group of host computers, switching elements, and interconnecting branches [IEEE96:683].   
**internetwork**– a network of networks


# 4.	网络威胁事件Incident

## 4.1.	网络攻击 attack  
define：**attack** – a series of steps taken by an attacker to achieve an unauthorized result  
属性：攻击设施、网络攻击武器、 受攻击者、受攻击设施、攻击行为、攻击参数、威胁效果目的  
实例：  

	攻击设施
攻击者使用的笔记本、搭建的命令控制服务器、下载服务器、邮件帐号等

	网络攻击武器
（扫描器、漏洞利用工具、木马远控）

	攻击 Attack action

	受攻击设施（攻击目标）target

	威胁效果目的
信息泄漏、完整性破坏服务拒绝、未授权访问、非法远程控制、勒索

## 4.2.	攻击行为action
攻击行为可以划分到不同的阶段，完成不同目标采取具体的行动
阶段、目标、行动

(一)	三阶段划分进入、保持、行动
Get in （engagement） 
突破防御机制进入目标网络、系统
侦查环境-》寻找并利用漏洞-》获得访问权限-》提升权限-》植入恶意代码-》控制恶意代码展开作业行动
Stay In （presence）  
横向移动扩散
隐匿作业行为（rootkit）
实现持久化（重启、补丁、系统更新等依旧掌握控制）
Act （effect）  
执行功能载荷（窃取数据、拒绝服务、篡改数据、勒索、挖矿）
在战术层与战略层产生负面影响

(二)	  阶段下的目标
1)	准备 Preparation  
扫描Sanning  

2)	交战阶段engagement

漏洞利用exploit  
水坑攻击  
黑客会利用软件或系统漏洞，在特定的网站上进行挂马，如果网站管理员在维护系统的时候不小心访问到这些网站，在没有打补丁的前提下，就会被植入木马，也会引发后续的拖库风险。
邮件钓鱼  
黑客会利用一些免杀的木马，并将其和一些管理员感兴趣的信息绑定，然后通过邮件发送给管理员，而当网站管理员下载运行后，也会导致服务器植入木马，引发后续的拖库风险。  
凭证访问 Credential Access  

投放Delivery:  

3)	存在 Presence

安装执行install/Execution  
内部侦查 Internal Reconnaissance  
提权 Privilege Escalation  
凭证访问 Credential Access  
横向移动Lateral Movement  
持久化Persistence  
命令控制Comand and Control （）C2）  
隐蔽Evasion  

4)	完成行动Act产生影响 Effect  
监控、
渗漏（窃取）、
修改（勒索）、
拒绝、flood – access a target repeatedly in order to overload the target’s capacity
破坏、
滥用资源Misuse of Resources（挖矿）


(三)	 目标下面具体动作  
  
凭证访问 Credential Access  
   [default password](https://github.com/cutek1982/cyberthreat/wiki/default-password)  A Default Credential vulnerability is a type of vulnerability that is most commonly found to affect the devices like modems, routers, digital cameras, and other devices having some pre-set (default) administrative credentials to access all configuration settings.  
   **Brute Force** a brute-force attack consists of an attacker trying many passwords or passphrases with the hope of eventually guessing correctly  

### 隐蔽Evasion  
[Timestomp](https://github.com/cutek1982/cyberthreat/wiki/Timestomp)    is a technique that modifies the timestamps of a file (the modify, access, create, and change times), often to mimic files that are in the same folder. This is done, for example, on files that have been modified or created by the adversary so that they do not appear conspicuous to forensic investigators or file analysis tools  

[Bypasshook](https://github.com/cutek1982/cyberthreat/wiki/bypass-user-mode-hooks)   bypass usermode hook，sandbox anylysis

[Privilege Escalation](https://github.com/cutek1982/cyberthreat/wiki/PrivilegeEscalation) 获取系统权限  

(四)	行为动作参数列表  
每个具体行为动作对应的参数

漏洞利用  CVE编号  
邮件链接      URL  
下载          URL  
邮件附件      附件MD5、附件名称  
暴力破解      协议 帐号 密码  


## 4.3.	攻击工具（Attack Tool）
 
Hacking tool A hacking tool is a program designed to assist with hacking, or a piece of software which can be used for hacking purposes.  
武器，是用于攻击的工具，也因此被用来威慑和防御  

### 4.3.1.	扫描渗透

### 4.3.2.	恶意代码

定义
命名

### 4.3.3 攻击框架


## 4.4.	Incident 
由一个攻击者为完成目的产生的一组攻击。区别其它攻击
incident - a group of attacks that can be distinguished from other attacks because of the distinctiveness of the attackers, attacks, objectives, sites, and timing.

	攻击者
Xx组织、APT代号、网络身份QQ号、手机号
attacker – an individual who attempts one or more attacks in order to achieve an objective. 
objective – the purpose or end goal of an incident. Based on their objectives, we have divided attackers into the following six categories:
