====================================
Linux 下 stm32 环境与工具
====================================

烧录工具准备
======================================

* st-util
* openocd
* arm-gcc

烧录工具使用

..code:: shell

   st-flash write build/out/lora_gateway.bin 0x8000000