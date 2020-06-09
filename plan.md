* Taint Source: 
    * 関数: jpeg_read_header(&cinfo, TRUE); 
    * 機能: jpegファイルのヘッダを読み込む。width,height,color channelが得られる。
    * syscall: [read](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/read.2.html) (syscall number: 0)
    
* Taint sink: 
    * 関数: alloc_jpeg(jpegData);
    * 機能: 大きさがsizeof(uint8_t)*width*height*color channelのメモリ領域をmallocする。
    * syscall: [brk](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/brk.2.html) (syscall number: 12)
               [mmap](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/mmap.2.html) (syscall number: 9)
　　　　　　　　
        
*手順:
    1. 読み込んだバイトを全部sinkする。 