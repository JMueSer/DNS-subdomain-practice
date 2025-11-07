# Add a DNS record to a sub-domain zone

In the first part of the activity we need to configure the subdomain **github.juanmuela.es** to point to **jmueser.github.io** so that it display a page.

For these we will need to enter the DNS zone of our domain and create a new record, I recommend choosing the **CNAME** type record since it is the one that we use in the practice, we select the **CNAME** type, we say that the host will be **github** and that we are looking for **jmueser.github.io** and we save the changes.

![Add DNS record screenshot](images/dns1.png)

We create a repository with the name that we selected, **jmueser.github.io**, and we create two files inside of the repository, the first will be **index.html** where we will put the website we want to display, and the second one will be a file called **CNAME** where we will write the subdomain, **github.juanmuela.es**, so that GitHub Pages can relate it to our subdomain.
Once this is configured and we have committed the files, this should be shown in our screens once we write **github.juanmuela.es** in our browser.

![Browser result screenshot](images/dns2.png)

---

In the second part we have to create another website to which we are redirected through our subdomain **aboutme.juanmuela.es**, first we will need to verify our custom domain, we need to go to our account setting and in pages custom domain we will see the option to add a custom domain. Once we select these option these instruction will come up.

![GitHub Pages custom domain screenshot](images/dns3.png)

Here it appears like **aboutme.juanmuela.es**, but this is because I had already verified me domain, so you only need to put your current domain, in my case **juanmuela.es**.  
If we follow the instructions and we create a new record in our DNS zone with the configuration that they provide, we should get something like this.

![DNS TXT record screenshot](images/dns4.png)

These is the actual configuration they gave me for my current domain, now if we go back to the configuration screen of GitHub and we click verify we should get our domain verified.  
Now we create a new CNAME record.

![CNAME record screenshot](images/dns5.png)

After this we will create the page that we will display, for these we will create our repository with an **index.html** file that will display what we want.  
After these in our repository settings we will need to go to **Pages** and right under “Build and development”, we configure it like this and we save it.  
Also these will automatically create the **CNAME** file in the repository.

![GitHub Pages settings screenshot](images/dns6.png)

Now if we write **aboutme.juanmuela.es** in our browser we should get something like this.

![About me website screenshot](images/dns7.png)

Whit these method we get an independent website where we have our domain verified and where we can enforce HTTPS to make it more secure as we sow in the pages configuration.
