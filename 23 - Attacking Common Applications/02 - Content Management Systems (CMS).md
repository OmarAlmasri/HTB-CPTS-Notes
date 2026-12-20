# WordPress - Discovery & Enumeration
## Discovery/Footprinting
There are five types of users on a standard WordPress installation.

1. **Administrator:** This user has access to administrative features within the website. This includes adding and deleting users and posts, as well as editing source code.
2. **Editor:** An editor can publish and manage posts, including the posts of other users.
3. **Author:** They can publish and manage their own posts.
4. **Contributor:** These users can write and manage their own posts but cannot publish them.
5. **Subscriber:** These are standard users who can browse posts and edit their profiles.

## Enumeration

WordPress sites can be identified by looking at the page source.

```sh
curl -s http://blog.inlanefreight.local | grep WordPress
```

```sh
curl -s http://blog.inlanefreight.local/ | grep themes
```

```sh
curl -s http://blog.inlanefreight.local/ | grep plugins
```

# Attacking WordPress

## Login Bruteforce

WPScan can be used to brute force usernames and passwords. The tool uses two kind of login bruteforce attacks, [xmlrpc](https://kinsta.com/blog/xmlrpc-php/) and wp-login.

```sh
sudo wpscan --password-attack xmlrpc -t 20 -U john -P
```

## Code Execution

With administrative access to WordPress, we can modify PHP source code to execute system commands.

```ad-tldr
Go to **Theme Editor**, edit an accessible file, add a PHP Web Shell to it, save the file and execute the web shell for RCE.
```

```ad-info
The [wp_admin_shell_upload](https://www.rapid7.com/db/modules/exploit/unix/webapp/wp_admin_shell_upload/) module from Metasploit can be used to upload a shell and execute it automatically.
```

## Leveraging Known Vulnerabilities

```ad-note
We can use the [waybackurls](https://github.com/tomnomnom/waybackurls) tool to look for older versions of a target site using the Wayback Machine. Sometimes we may find a previous version of a WordPress site using a plugin that has a known vulnerability. If the plugin is no longer in use but the developers did not remove it properly, we may still be able to access the directory it is stored in and exploit a flaw.
```

