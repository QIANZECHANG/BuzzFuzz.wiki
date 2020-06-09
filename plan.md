* 検査対象プログラム: [jpegをRGBからGREYに変換する](https://github.com/QIANZECHANG/BuzzFuzz/blob/master/program/program_2.c)
* Taint Source: 
    * **jpeg_read_header(&cinfo, TRUE);** 
      * 機能: jpegファイルのヘッダを読み込む。width,height,color channelが得られる。
      * syscall: [read](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/read.2.html) (syscall number: 0) 
    * **alloc_jpeg(jpegData);**
      * 機能: 大きさがsizeof(uint8_t)*width*height*color channelのメモリ領域をmallocする。
      * syscall: 
        * [brk](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/brk.2.html) (syscall number: 12) **x**
        * [mmap](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/mmap.2.html) (syscall number: 9)
* Taint Sink:
    * **jpeg_read_scanlines(&cinfo, &row, 1);** 
      * 機能: &cinfoから一行ずつで画素値を読んで&rowに保存する。
      * syscall: [read](https://linuxjm.osdn.jp/html/LDP_man-pages/man2/read.2.html) (syscall number: 0)　　　　　　　　 
* 手順:
    * 注意点: Taint SouceとTaint Sinkがともにsyscall readを注目するため、  
read( ssize_t read(int fd, void *buf, size_t count); )  
の*bufパラメータをcheckし、colorがない場合でcolorをつけ、colorがある場合でalertする。
    1. 読み込んだバイトを全部colorをつける。
    2. mmap( void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset); )  
のlengthパラメータをcheckする。colorがある場合は、リターンするアドレスに同じなcolorをつける。
    3. readの*bufパラメータをcheckし、colorがある場合はalertする。
    4. 影響があるバイト列をhash tableに記録する。
    5. hash tableを参考してfuzzed input testを生成する。
* 議論:
    1. brk( int brk(void *addr);  )はプログラムブレーク(program break)の場所を変更するだけなので、jpeg imageのsizeからの影響がない。だから、mmapに注目するだけでいいと考える。
    2. 現時点で、BuzzFuzzの全部の機能を実現する方法をまだ考えない。（例えば、全部のsyscallをattack pointとする）
    3. mallocのときに、length=sizeof(uint8_t)*width*height*color channelのような演算があるため、演算式に対してのTaint Tracingも必要があると考える。演算結果にcolorをつける方法がよくわからないです。