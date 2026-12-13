# Hardware standard



## Roles:



### Developers: 

Model: Lenovo ThinkPad T14 Gen 7

Price: 1 303 800 KZT

Date checked: 13.12.2026

||CPU|RAM|Storage|
|-|-|-|-|
|Characteristics|8 cores, 8 threads|32GB|1TB|
|Arguments|Developers run a host OS, an IDE, Docker containers, and local virtual machines at the same time. Having 8 physical cores means the OS scheduler can give different VMs and compiler tasks their own cores instead of making everything wait in line|The host OS, browser, IDE, and two guest VMs easily use 18–24 GB together. If RAM runs out, the OS starts swapping memory pages to the disk (thrashing), which makes the whole laptop freeze. 32 GB keeps everything in actual RAM so it stays fast|VM disk images, Docker images, and project files eat up a ton of space. 1 TB SSD gives plenty of room for fast disk read/write speeds when booting VMs, and keeps the drive from getting too full, which prevents SSD from slowing down|



### Sales \& operations:

Model: Lenovo ThinkBook 16 G9

Price: 641 146 KZT

Date checked: 13.12.2026

||CPU|RAM|Storage|
|-|-|-|-|
|Characteristics|10 cores, 16 threads|16GB|512GB|
|Arguments|Sales and operations keep many browser tabs, CRM pages, spreadsheets, and video calls open at once. 10 cores and 16 threads let the OS switch quickly between background tasks and active calls without lagging|Modern browsers create a separate OS process for each tab, which uses a lot of memory. 16 GB is enough to hold a normal office working set without heavy swapping, while avoiding paying for 32 GB of RAM that would sit empty|Shared company documents live on the Linux Samba file server, so local storage only needs to hold Windows 11 Pro, office apps, and temporary cache. 512 GB is plenty and keeps boot times and file opening fast|



### Management:

Model: ASUS Zenbook 14 OLED

Price: 567 927 KZT

Date checked: 13.12.2026

||CPU|RAM|Storage|
|-|-|-|-|
|Characteristics|8 cores, 8 threads|16GB|512GB|
|Arguments|Managers mostly use email, documents, spreadsheets, and video calls. 8 physical cores handle all of that easily without overheating or draining the battery too fast during meetings and travel|Same logic as Sales \& Operations, 16 GB is plenty to keep their browser tabs, documents, and calls loaded in memory without any page-fault slowdowns, without paying extra for dev-level specs|Fast SSD speeds mean the laptop wakes up from sleep right away between meetings and opens files quickly, while main company data stays backed up on the shared server|



## Total cost:

1 303 800 \* 6 + 641 146 \* 6 + 567 927 \* 3 = *13 373 457 KZT*

