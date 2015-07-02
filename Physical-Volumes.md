Physical volume will be created with the following options:

1. RAID 6

   dataalignment: 1280K

 pvcreate --dataalignment 1280K <disk>

2. RAID 10

   dataalignment: 1536K

 pvcreate --dataalignment 1536K <disk>

3. JBOD

   dataalignment: 256K

 pvcreate --dataalignment 256K <disk>

