Welcome to the function-call-analyzer wiki!




Compilling Wt Hello world.


#### stat: No such file or directory
Add --docroot=.

./test  --http-address 0.0.0.0 --http-port 8080 --docroot=.


[2015-Apr-24 06:42:42.932031] 5978 - [info] "WServer/wthttp: fatal: Document root ("""") not valid."



#### mix

XXX:~/tmp/hello$ ld -o test  hello.o -lc -lwt -lboost_signals  -L/usr/lib/x86_64-linux-gnu -lstdc++
ld: hello.o: undefined reference to symbol '_Unwind_Resume@@GCC_3.0'
//lib/x86_64-linux-gnu/libgcc_s.so.1: error adding symbols: DSO missing from command line
XXX:~/tmp/hello$ ld -o test  hello.o -lc -lwt -lboost_signals  -L/usr/lib/x86_64-linux-gnu -lstdc++ -l gcc_s
ld: cannot find -lgcc_s
XXX:~/tmp/hello$ ls /lib/x86_64-linux-gnu/libgcc_s*
/lib/x86_64-linux-gnu/libgcc_s.so.1
XXX:~/tmp/hello$ sudo ln -s /lib/x86_64-linux-gnu/libgcc_s.so
XXX:~/tmp/hello$ ld -o test  hello.o -lc -lwt -lboost_signals  -L/usr/lib/x86_64-linux-gnu -lstdc++ -l gcc_s
ld: cannot find -lgcc_s
XXX:~/tmp/hello$ sudo ln -s /lib/x86_64-linux-gnu/libgcc_s.so.1  /lib/x86_64-linux-gnu/libgcc_s.so
XXX:~/tmp/hello$ ld -o test  hello.o -lc -lwt -lboost_signals  -L/usr/lib/x86_64-linux-gnu -lstdc++ -l gcc_s
ld: warning: cannot find entry symbol _start; defaulting to 00000000004032d0
hello.o: In function `main':
hello.C:(.text+0x543): undefined reference to `Wt::WRun(int, char**, boost::function<Wt::WApplication* (Wt::WEnvironment const&)>)'
hello.o: In function `__static_initialization_and_destruction_0(int, int)':
hello.C:(.text+0x5aa): undefined reference to `__dso_handle'
ld: test: hidden symbol `__dso_handle' isn't defined
ld: final link failed: Bad value



#### undefined reference to Wt::WRun

See: http://redmine.webtoolkit.eu/boards/2/topics/148

g++ -o test  hello.o -lc -lwt -lboost_signals  -L/usr/lib/x86_64-linux-gnu -lstdc++ -l gcc_s
hello.o: In function `main':
hello.C:(.text+0x543): undefined reference to `Wt::WRun(int, char**, boost::function<Wt::WApplication* (Wt::WEnvironment const&)>)'
collect2: error: ld returned 1 exit status
cadm@alpha:~/tmp/hello$ g++ -o test  hello.o -lc -lwt -lboost_signals  -L/usr/lib/x86_64-linux-gnu -lstdc++ -l gcc_s -lwthttp
