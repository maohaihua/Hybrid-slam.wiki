 gitlab之邮箱配置

一、gitlab配置邮件通知功能

编辑/etc/gitlab/gitlab.rb 文件


	
#配置如下
 
gitlab_rails['gitlab_email_enabled'] = true
gitlab_rails['gitlab_email_from'] = 'admin@nideyuan.com'
gitlab_rails['gitlab_email_display_name'] = 'admin'
gitlab_rails['gitlab_email_reply_to'] = 'noreply@nideyuan.com'
 
 
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.exmail.qq.com"
gitlab_rails['smtp_port'] = 25
gitlab_rails['smtp_user_name'] = "admin@nideyuan.com"
gitlab_rails['smtp_password'] = "密码"
gitlab_rails['smtp_domain'] = "nideyuan.com"
gitlab_rails['smtp_authentication'] = "login"

保存退出后，重新执行 gitlab-ctl reconfigure


HowTo configure Redmine to mail to MS Exchange server

MS Exchange works the same way as other SMTP servers: just edit your config/configuration.yml file with your favorite text editor. Initially, the production section should look something like this:

production:
    delivery_method: :smtp
    smtp_settings:
      address: smtp.example.net
      port: 25
      domain: example.net
      authentication: :login
      user_name: redmine@example.net
      password: redmine

Usually MS Exchange will not require authentication information for outgoing (SMTP) email, so you can just comment out domain, authentication, user_name and password lines. Then, change address to point to the IP or DNS name of your Exchange server. (if using a DNS name, make sure your web server can resolve it using ping!)

production:
    delivery_method: :smtp
    smtp_settings:
      address: your_exchange_server_address
      port: 25
      #domain: example.net
      #authentication: :login
      #user_name: redmine@example.net
      #password: redmine

You may also have to change the port, depending on your Exchange server's configuration.

It should also be possible to allow outgoing email instead of just outgoing, by re-enabling the authentication and configuring the domain, username, and password correctly. However, this will require a separate email account to be created specifically for Redmine; you'll have to ask your Exchange server administrator about creating such an account.