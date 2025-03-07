### Enable TLS on the server:

Note from lab: A self-signed certificate is acceptable for testing but not production. If you expose your self-signed certificate to the internet, visitors to your site are greeted by security warnings.

Note from lab: **launch a free-tier EC2 Amazon Linux 2 (HVM) instance NOTE: NOT AMAZON LINUX 2023 - that will cause issues with the next lab!**

Starting this lab is pretty simple. Much like our previous LAMP labs we will want to make a key pair, security group, and an instance that connects to them before we can then SSH into them. 

Key Pair:

![image](https://github.com/user-attachments/assets/96528d12-a02c-4d35-8d34-61f986e375e9)

Sec Group: 

![image](https://github.com/user-attachments/assets/b2279b79-bd61-47b1-a518-7137e45ee4c0)

Instance:

![image](https://github.com/user-attachments/assets/6ff33e32-ee63-4178-b197-648e64839f0a)

Once we SSH into the lab we can really get started. We will first want to check if httpd is enabled:

![image](https://github.com/user-attachments/assets/3db2aa37-925c-4880-9612-9b96f9235f73)

If it is not enabled enable it and if you can't enable it then make sure it is installed using `sudo yum install httpd` and enable it once installed.

Double check the service is started to be safe:

![image](https://github.com/user-attachments/assets/cc03bef9-eb55-4b87-bcec-dbb3358a2ac2)

Run a quick update on the machine to make sure all the packages are up to date by using `sudo yum update -y`

Note from lab: The `-y` option installs the updates without asking for confirmation. If you would like to examine the updates before installing, you can omit this option.

We will then want to install mod_ssl using `sudo yum install -y mod_ssl`:

![image](https://github.com/user-attachments/assets/c4a6c1f1-cd40-4631-8a3d-8cc58534c4ea)

The instance now has the following files that we will use to configure the secure server and create a certificate for testing:

`/etc/httpd/conf.d/ssl.conf` and `/etc/pki/tls/certs/make-dummy-cert`

Note from lab: The configuration file for mod_ssl. It contains directives telling Apache where to find encryption keys and certificates, the TLS protocol versions to allow, and the encryption ciphers to accept.

Note from lab: A script to generate a self-signed X.509 certificate and private key for your server host. This certificate is useful for testing that Apache is properly set up to use TLS. Because it offers no proof of identity, it should not be used in production. If used in production, it triggers warnings in Web browsers.

Then run the commands in the screenshot:

![image](https://github.com/user-attachments/assets/aee73eee-a5ae-4e17-a3e0-f6e6b0db81b3)

The file we just made contains both a self-signed certificate and the certificate's private key. Apache requires the certificate and key to be in PEM format.

The file will look something like this:

![image](https://github.com/user-attachments/assets/2a51e8e3-d37f-4e7a-8061-993790ff24bb)

We now want to open the `/etc/httpd/conf.d/ssl.conf` directory to comment out the `SSLCertificateKeyFile /etc/pki/tls/private/localhost.key` line. I will be using nano.

![image](https://github.com/user-attachments/assets/3ea7d138-0fa3-40b3-aeca-d245a4857527)

Make sure the changes are saved and restart Apache:

![image](https://github.com/user-attachments/assets/61e2de5f-cfbc-4614-a716-0df660e1ca89)

Note from lab: Make sure that TCP port 443 is accessible on your EC2 instance via your Inbound Security Group

![image](https://github.com/user-attachments/assets/c229587a-d4e4-431f-a348-01e492296e5d)

Deliverable 1:

![image](https://github.com/user-attachments/assets/957f91ce-0fc4-488e-96cb-21e0356b8584)

***
### Test and harden your TLS Server;

On this website we will want to enter the public DNS IP from our instance https://www.ssllabs.com/ssltest/

![image](https://github.com/user-attachments/assets/4fd5c5ef-a32b-478c-8a56-90a77ff1f477)

Once the test is completed we will see this:

![image](https://github.com/user-attachments/assets/6f2826af-8f26-451f-b993-3b2ac8b00c87)

***
Notes from lab:

Though the overview shows that there are Trust issues as you used a self-signed certificate - the rest of the configuration is mostly sound. The detailed report may flag several potential problems, such as:

✗ The RC4 cipher is supported for use by certain older browsers. A cipher is the mathematical core of an encryption algorithm. RC4, a fast cipher used to encrypt TLS data-streams, is known to have several [serious weaknessesLinks to an external site.](http://www.imperva.com/docs/hii_attacking_ssl_when_using_rc4.pdf). Unless you have very good reasons to support legacy browsers, you should disable this.

✗ Old TLS versions are supported. The configuration supports TLS 1.0 (already deprecated) and TLS 1.1 (on a path to deprecation). Only TLS 1.2 has been recommended since 2018.

✗ Forward secrecy is not fully supported. [Forward secrecyLinks to an external site.](https://en.wikipedia.org/wiki/Forward_secrecy) is a feature of algorithms that encrypt using temporary (ephemeral) session keys derived from the private key. This means in practice that attackers cannot decrypt HTTPS data even if they possess a web server's long-term private key.
***

To fix the TLS config we will need to edit the file `/etc/httpd/conf.d/ssl.conf` and comment out the line `SSLProtocol all -SSLv3` and add the directive `SSLProtocol -SSLv2 -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2` underneath:

![image](https://github.com/user-attachments/assets/c8ad49c4-a088-42f4-883b-980d194717d5)

***
Notes from lab:

This directive explicitly disables SSL versions 2 and 3, as well as TLS versions 1.0 and 1.1. The server now refuses to accept encrypted connections with clients using anything except TLS 1.2. The verbose wording in the directive conveys more clearly, to a human reader, what the server is configured to do.

Disabling TLS versions 1.0 and 1.1 in this manner blocks a small percentage of outdated web browsers from accessing your site.
***

Now we want to edit the file `/etc/httpd/conf.d/ssl.conf` and comment out the line `SSLCipherSuite`:

![image](https://github.com/user-attachments/assets/6b3fdf46-f1c4-4fa9-a1aa-d38f7a24d78a)

Using this website https://ssl-config.mozilla.org/#server=apache&version=2.4.62&config=intermediate&openssl=1.1.0&guideline=5.7 we want to enter the following information:

![image](https://github.com/user-attachments/assets/4f4cf732-addf-4c08-98d9-8c11f6cbc11d)

Once we hit the enter key it will provide us with a lot of information but we only want the SSLCipherSuite and we can copy it and put it into the file we just edited:

![image](https://github.com/user-attachments/assets/a151d46a-1acc-4302-bef4-adb5b79d4b59)

There is much more to that cipher but it gets cut off by the screen.

Just below that section in the file, we will want to uncomment the highlighted directive:

![image](https://github.com/user-attachments/assets/118f6451-534b-44c9-bf77-1891ed1643d0)

***
Note from lab: This directive forces the server to prefer high-ranking ciphers, including (in this case) those that support forward secrecy. With this directive turned on, the server tries to establish a strong secure connection before falling back to allowed ciphers with lesser security.
***

Now we want to save the changes and restart Apache and go back to https://www.ssllabs.com/ssltest/ and clear the cache before putting the DNS IP back into the website.

Deliverable 2:

![image](https://github.com/user-attachments/assets/84773345-5182-488c-a1de-edeb073f74f5)

 