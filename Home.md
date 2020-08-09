## How install libraries in linux.

for example we'll use **Linux Mint**. We accept that we will do this for the **max** user.

*1. Create directory for local user. In this directory we will store our custom libraries.

    `$mkdir /home/max/libs`

*2. Create file file **/ect/ld.so.conf.d/max.conf** with the following content:

    `/home/max/libs`

*3. Updates the necessary links and cache:

    `$sudo ldconfig`

*4. To watch cache libraries:

    `$ldconfig -p`
