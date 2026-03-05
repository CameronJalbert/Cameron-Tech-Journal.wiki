# vCenter SSO 

<img width="578" height="269" alt="image" src="https://github.com/user-attachments/assets/4fd76ef6-d398-4974-bc8b-0d5131d65846" />

* Begin Providing the info needed for the Vcenter client. 

<img width="567" height="408" alt="image" src="https://github.com/user-attachments/assets/65ed3df7-d420-4782-9cf3-f39ae7e746c4" />

* Tiny Provision 

<img width="621" height="304" alt="image" src="https://github.com/user-attachments/assets/25185ea6-7eaa-4d61-825a-507c2faa9011" />

* Select a storage device. 

<img width="609" height="560" alt="image" src="https://github.com/user-attachments/assets/3167d3f8-c2c8-4ae9-a2b1-6456c814979b" />

* Setup network info for vCenter

<img width="627" height="420" alt="image" src="https://github.com/user-attachments/assets/1967e02c-84a1-44d5-bfc4-e18fe2f8a2d4" />


* Use ntp time zoning for proper time alignment across all machines. IMPORTANT. 


<img width="606" height="577" alt="image" src="https://github.com/user-attachments/assets/bc5a310a-78da-4d70-bb9d-ed177e006657" />

* Details page to make sure everything looks good

<img width="620" height="540" alt="image" src="https://github.com/user-attachments/assets/16540d06-2d5e-40de-b710-a4c307f60971" />

* Link ESXi with vCenter

<img width="615" height="365" alt="image" src="https://github.com/user-attachments/assets/451050cb-5a08-47f2-a0cf-74ab860072a0" />

* Add AD to vCenter for SSO 

<img width="628" height="311" alt="image" src="https://github.com/user-attachments/assets/99a2b5e5-8ce3-42d8-b8ce-9a5fa570a525" />

* Then add domain admin to admin group in vCenter 

## Problems I ran into 


<img width="621" height="298" alt="image" src="https://github.com/user-attachments/assets/753bcf3b-cb7d-4796-a038-c7a95b59b65e" />

My management machine had issues due to storage spilling over and failing to boot. The solution was to allocate more storage through my hypervisor and then proceeding to partition it on the vm. This took some time since I didn't know that after allocating storage, it had to be partitioned. 

* Thanks to the use of AI It was able to walk me through how I needed to do this. Thank you Mr. GPT 

<img width="622" height="619" alt="image" src="https://github.com/user-attachments/assets/4e0bfc02-c781-465f-9133-127a2dc61fc0" />

