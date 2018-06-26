In the below example I have appended the below to my /etc/httpd/conf/http.conf file.  

This is to serve git repositories from /ansible/projects/  

     

      
**#/etc/httpd/conf/http.conf**

**Alias /ansible  "/ansible/projects/"**   
     **<Directory "/ansible/projects">**
    **AllowOverride All**
    **Options Indexes FollowSymLinks Includes MultiViews**
    **Require all granted**
**</Directory>**
**SetEnv GIT_PROJECT_ROOT /ansible/projects**
**SetEnv GIT_HTTP_EXPORT_ALL**
**ScriptAlias /git/ /usr/libexec/git-core/git-http-backend**          
       
        

      
     
Next step is to create a repository in "/ansible/projects/" called work.  
 
     

**git init /ansible/projects/work**
This will also create a .git directory and the full path being "/ansible/projects/work/.git"
    

In my home ~/.bashrc file, I have added two git variables
**export GIT_WORK_TREE=/ansible/projects/work**
**export GIT_DIR=/ansible/projects/work/.git**

Another step is to have a post-update file in the .git/hooks directory
**cd /ansible/projects/work/.git/hooks**
**cp -p post-update.sample post-update**

In my home ~/.bash_profile, I added /usr/libexec/git-core to the $PATH variable
**PATH=$PATH:/usr/libexec/git-core**

The most important step is to have the web user (apache) aware of the repository and configuration.
**cd /ansible/projects/work/.git**
**sudo -u apache git update-server-info    **


