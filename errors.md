  Compiling fraust-echo v0.1.0 (file:///home/ssd-laptop/fraust-echo)
   Compiling clap v2.20.5
warning: In file included from cpp/basic.cpp:336:0:
warning: cpp/echo.cpp: In member function ‘virtual void mydsp::buildUserInterface(UI*)’:
warning: cpp/echo.cpp:115:43: warning: deprecated conversion from string constant to ‘char*’ [-Wwrite-strings]
warning:    interface->openVerticalBox("echo-simple");
warning:                                            ^
warning: cpp/echo.cpp:116:42: warning: deprecated conversion from string constant to ‘char*’ [-Wwrite-strings]
warning:    interface->openVerticalBox("echo  1000");
warning:                                           ^
warning: cpp/echo.cpp:117:79: warning: deprecated conversion from string constant to ‘char*’ [-Wwrite-strings]
warning:    interface->addHorizontalSlider("feedback", &fHslider0, 0.f, 0.f, 100.f, 0.1f);
warning:                                                                                ^
warning: cpp/echo.cpp:118:83: warning: deprecated conversion from string constant to ‘char*’ [-Wwrite-strings]
warning:    interface->addHorizontalSlider("millisecond", &fHslider1, 0.f, 0.f, 1000.f, 0.1f);
warning:                                                                                    ^
   Compiling portaudio-sys v0.1.1
warning: redundant linker flag specified for library `portaudio`

   Compiling portaudio-rs v0.3.0
warning: unused import: `std::fmt::format`
 --> src/main.rs:8:5
  |
8 | use std::fmt::format;
  |     ^^^^^^^^^^^^^^^^
  |
  = note: #[warn(unused_imports)] on by default

warning: unused import: `std::thread`
  --> src/main.rs:10:5
   |
10 | use std::thread;
   |     ^^^^^^^^^^^
   |
   = note: #[warn(unused_imports)] on by default

warning: unused import: `std::cmp::min`
  --> src/main.rs:12:5
   |
12 | use std::cmp::min;
   |     ^^^^^^^^^^^^^
   |
   = note: #[warn(unused_imports)] on by default

warning: unused import: `hostapi`
  --> src/main.rs:18:25
   |
18 | use portaudio::{stream, hostapi, device};
   |                         ^^^^^^^
   |
   = note: #[warn(unused_imports)] on by default

warning: unused import: `SubCommand`
  --> src/main.rs:21:22
   |
21 | use clap::{Arg, App, SubCommand};
   |                      ^^^^^^^^^^
   |
   = note: #[warn(unused_imports)] on by default

warning: constant item is never used: `CHANNELS`
  --> src/main.rs:26:1
   |
26 | const CHANNELS: i32 = 2;
   | ^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: #[warn(dead_code)] on by default

warning: constant item is never used: `NUM_SECONDS`
  --> src/main.rs:27:1
   |
27 | const NUM_SECONDS: i32 = 5;
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: #[warn(dead_code)] on by default

warning: constant item is never used: `FRAMES_PER_BUFFER`
  --> src/main.rs:31:1
   |
31 | const FRAMES_PER_BUFFER: u32 = 4096;
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: #[warn(dead_code)] on by default

warning: field is never used: `evttype`
  --> src/main.rs:51:3
   |
51 |   evttype: SeType
   |   ^^^^^^^^^^^^^^^
   |
   = note: #[warn(dead_code)] on by default

warning: variable does not need to be mutable
   --> src/main.rs:166:9
    |
166 |     let mut outflts = [0.0;10000];
    |         ^^^^^^^^^^^
    |
    = note: #[warn(unused_mut)] on by default

warning: unused variable: `outflts`
   --> src/main.rs:166:9
    |
166 |     let mut outflts = [0.0;10000];
    |         ^^^^^^^^^^^
    |
    = note: #[warn(unused_variables)] on by default

warning: unused variable: `volstring`
   --> src/main.rs:168:9
    |
168 |     let volstring = CString::new("Volume").unwrap();
    |         ^^^^^^^^^
    |
    = note: #[warn(unused_variables)] on by default

warning: variable does not need to be mutable
   --> src/main.rs:176:9
    |
176 |     let mut loopcount = 0;
    |         ^^^^^^^^^^^^^
    |
    = note: #[warn(unused_mut)] on by default

warning: unused variable: `loopcount`
   --> src/main.rs:176:9
    |
176 |     let mut loopcount = 0;
    |         ^^^^^^^^^^^^^
    |
    = note: #[warn(unused_variables)] on by default

warning: variable does not need to be mutable
   --> src/main.rs:177:9
    |
177 |     let mut buflen = 0;
    |         ^^^^^^^^^^
    |
    = note: #[warn(unused_mut)] on by default

warning: unused variable: `buflen`
   --> src/main.rs:177:9
    |
177 |     let mut buflen = 0;
    |         ^^^^^^^^^^
    |
    = note: #[warn(unused_variables)] on by default

warning: variable does not need to be mutable
   --> src/main.rs:179:9
    |
179 |     let mut bufidx = bufmaxu - 1;
    |         ^^^^^^^^^^
    |
    = note: #[warn(unused_mut)] on by default

warning: unused variable: `bufidx`
   --> src/main.rs:179:9
    |
179 |     let mut bufidx = bufmaxu - 1;
    |         ^^^^^^^^^^
    |
    = note: #[warn(unused_variables)] on by default

warning: unused variable: `s`
   --> src/main.rs:258:10
    |
258 |       Ok(s) => println!("oscthread exited ok"),
    |          ^
    |
    = note: #[warn(unused_variables)] on by default

warning: unused variable: `src`
   --> src/main.rs:315:15
    |
315 |     let (amt, src) = try!(socket.recv_from(&mut buf));
    |               ^^^
    |
    = note: #[warn(unused_variables)] on by default

warning: unused variable: `e`
   --> src/main.rs:319:11
    |
319 |       Err(e) => {
    |           ^
    |
    = note: #[warn(unused_variables)] on by default

warning: the `path:` in this pattern is redundant and can be removed
   --> src/main.rs:326:22
    |
326 |       osc::Message { path: ref path, arguments: ref args } => {
    |                      ^^^^^^^^^^^^^^
    |
    = note: #[warn(non_shorthand_field_patterns)] on by default

warning: unused result which must be used
   --> src/main.rs:341:13
    |
341 |             sender.send(se);
    |             ^^^^^^^^^^^^^^^^
    |
    = note: #[warn(unused_must_use)] on by default

