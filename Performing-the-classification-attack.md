After you generated a model, the classification attack is used to classify the keystrokes in some file.
For example, if you have a model that was trained for the victim's keyboard and you have another file with unknown keystrokes you can use the Acoustic keylogger to classify those keystrokes.
run:
`python3.7 classification_attack.py --target_file <target file> --model_file <model file>`

For example, we did this attack on the recordings of the text that is written on the ring from Lord of the rings.
We got the following output:
python3.7 classification_attack.py --target_file ../samples/k260_target/target_3.wav --model_file ../model_for_disk<br>
processing ../samples/k260_target/target_3.wav<br>
/home/yossigor/Technion/security_project/AcousticKeylogger/Listener.py:23: UserWarning: Given audio is mono
  warnings.warn('Given audio is mono')<br>
Listening completed<br>
DISPATCHER:processing data...<br>
Dispatching completed<br>
File processing completed<br>
0 - ['o', 'U-', 'U0', 'i', 'p', 'U9', 'k', '}', 'u', 'HOME']<br>
1 - ['b', 'n', '}', 'k', 'R\\', 'h', 'LEFT', '<', 'm', 'o']<br>
2 - ['U3', 'a', 'F3', '/', 'F2', 'L\\', 'U2', 'd', 'U1', 'z']<br>
3 - ['_', 'LSHIFT', 'U9', 'h', 'n', 'U6', 'o', 'b', 'v', 'DEL']<br>
4 - ['U5', 'y', 'r', 'TILD', 'g', 'N-', 'w', 'd', 'N+', 'q']<br>
5 - ['i', 'U0', 'U9', '<', 'N4', 'U-', 'p', 'k', 'l', 'u']<br>
6 - ['u', 'U6', 'g', 'w', 'c', 'f', 'RIGHT', 'y', 'F4', 't']<br>
7 - ['g', 'a', 'f', 'd', 'w', '/', 'r', 'q', 'N+', 's']<br>
8 - ['_', 'n', 'h', 'c', ';', 'b', 'LSHIFT', 'N+', 'v', 'N*']<br>
9 - ['/', 'r', 't', 'g', 'd', 'INS', 'N-', 'y', 'U5', 'l']<br>
10 - ['U0', 'N4', ';', '{', 'o', 'U-', 'U9', 'PB', 'NOTE', 'l']
11 - ['_', 'WINKEY', 'g', 'INS', 'HOME', 'RALT', 'CTRL', 'BACKSPACE', 'ENTER', 'PS']<br>
12 - ['r', 'ESC', 'TILD', 'y', 'U1', 'a', '/', 'U5', 'N-', ';']<br>
13 - ['U9', 'u', 'F12', 'PS', 'n', 'SL', 'U8', 'm', 'h', 'F7']<br>
14 - [';', 'U-', 'U+=', "'", 'o', 'l', 'N*', '>', 'p', '{']<br>
15 - ['q', 'e', 'y', 'N-', '/', 'a', 'r', 'U2', '>', 's']<br>
16 - ['_', 'ENTER', 'LEFT', 'RALT', 'NOTE', 'CTRL', 'LALT', '>', 'c', 'UP']<br>
17 - ['t', 'y', 'U5', 'U4', 'N6', 'U3', 'U2', '>', 'F2', 'U8']<br>
18 - ['h', 'y', 'U5', 'n', 'F5', 'j', 'v', 'u', 'PD', 'F4']<br>
19 - ['/', 'N-', 'y', 'q', 'w', '>', 'g', '{', 'd', 'r']<br>
20 - ['m', 'k', 'o', 'U9', 'i', 'UP', 'n', 'j', 'N7', 'DOWN']<br>
21 - ['RALT', '_', 'N+', 'ESC', 'NOTE', '>', 'LALT', 'q', 'RIGHT', 'w']<br>
22 - ['a', 'q', 'N+', 'N-', 'w', 'd', '{', 's', 'U3', '/']<br>
23 - ['l', ';', '>', 'F11', '{', 'U-', 'p', 'F10', 'F12', '/']<br>
24 - ['p', "'", 'U-', '{', 'q', 'N-', 'l', '}', 'PU', '>']<br>
25 - ['RALT', '_', 'LALT', 'ENTER', 'INS', 'HOME', 'CTRL', 'NOTE', 'g', 'f']<br>
26 - ['U0', 'o', 'F8', 'F9', 'U9', 'F11', 'ESC', 'p', 'SL', 'F10']<br>
27 - ['n', 'h', 'j', 'b', 'o', 'NUMLOCK', 'y', 'U+=', 'DEL', 'N7']<br>
28 - ['U5', 'e', 'ESC', 'w', 'a', 'N-', 'z', 's', "'", 'r']<br>
29 - ['_', 'INS', 'N+', 'CTRL', 'NOTE', 'v', 'c', 'f', 'PS', 'ENTER']<br>
30 - ['r', 'y', 'g', 'TILD', 'U5', 'e', 'q', 'ESC', 't', 'v']<br>
31 - ['i', '<', 'u', 'm', 'U9', 'UP', 'k', 'o', '>', 'F7']<br>
32 - ['n', 'h', 'b', 'u', 'k', 'R\\', 'y', '<', 'N0', 'm']<br>
33 - ['a', 'N-', 'g', ';', '/', 'U4', 'U2', 'w', 'c', 'q']<br>
34 - ['_', 'DEL', 'h', 'U+=', 'n', 'LSHIFT', 'o', 'R\\', 'j', 'LALT']<br>
35 - ['y', 'r', 'f', 't', 'U5', 'a', 'N-', 'N6', 'v', 'U4']<br>
36 - ['U-', 'o', 'U0', '{', ';', 'U9', "'", '}', 'u', 'U+=']<br>
37 - ['_', 'g', 'LALT', 'v', 'F5', 'F6', 'c', 'CTRL', 'U4', 'INS']<br>
38 - ['f', 'L\\', 'c', 'd', 'w', 'g', '}', 'v', 't', 'F5']<br>
39 - ['U9', 'i', 'o', 'U0', 'U8', 'u', 'END', 'PU', 'l', 'DOWN'<br>]
40 - ['j', 'n', 'U7', 'o', 'U-', 'k', 'u', 'm', 'DEL', 'l']<br>
41 - ['a', 'L\\', 'N-', '/', 'd', 'TILD', 'w', 'N3', 'q', 'r']<br>
42 - ['_', 'c', 'INS', 'U6', 'ENTER', 'F5', 'F9', 'PU', 'n', 'LALT']<br>
43 - ['U5', 'U6', 'r', 't', 'U4', 'y', 'N5', 'U7', 'd', '>']<br>
44 - ['h', 'n', 'U3', 'j', 'U6', 'u', 'y', 'v', 'U4', 'DEL']<br>
45 - ['f', 'N*', 'NENTER', 'U3', 'd', 'R\\', 'c', 'b', 'N4', 'y']<br>
46 - ['m', '<', '>', 'F12', 'o', 'N4', 'i', 'k', 'PU', 'NUMLOCK']<br>
47 - ['CTRL', 'l', 'SL', 'q', 'NOTE', 'F5', 'N+', 'U4', 'NENTER', 'U8']<br>
48 - ['o', 'U0', 'U-', '}', 'm', 'n', 'R\\', '{', 'LEFT', 'U9']<br>
49 - ['h', 'n', 'm', 'j', 'F10', 'DEL', 'k', 'u', 'NUMLOCK', '}']<br>
50 - ['g', 'a', 'r', '/', 'e', '}', '{', 'q', ';', 'R\\']<br>
51 - ['_', 'h', 'LALT', 'DEL', 'v', 'RSHIFT', 'n', 'c', 'U+=', 'LSHIFT']<br>
52 - ['N-', 'w', 'U5', 'r', 't', 'y', 'g', 'q', '/', 'TILD']<br>
53 - ['k', 'i', 'U0', 'U9', '<', 'y', 'U7', 'HOME', '>', '/']<br>
54 - ['n', 'j', 'NUMLOCK', 'i', 'h', 'o', 'DEL', '{', 'u', 'INS']<br>
55 - ['a', '{', 'q', '/', 'LCTRL', 'N6', 'N-', 'p', 'L\\', 'w']<br>
56 - ['_', 'v', 'h', 'BACKSPACE', 'j', 'U0', 'RSHIFT', 'b', 'F8', 'LALT']<br>
57 - ['t', 'y', 'U5', 'U4', 'U6', 'x', 'L\\', 'w', 'a', 'z']<br>
58 - ['U0', 'U-', 'o', 'DEL', 'N+', 'PB', '{', 'U9', 'R\\', 'PS']<br>
59 - ['_', 'N-', 'R\\', 'LALT', '/', 'INS', 'w', 'HOME', 'c', 'ENTER']<br>
60 - ['R\\', 'h', '}', '{', 'a', 'BACKSPACE', 'y', 'N-', 'LALT', 'w']<br>
61 - ['r', 'y', 'g', '/', '>', 'N-', 'U5', 'q', 'w', 'c']<br>
62 - ['i', 'U9', 'U0', 'U8', 'N4', '/', '<', ';', 'o', 'm']<br>
63 - ['n', 'j', 'R\\', 'm', 'i', 'h', 'b', 'F12', 'NUMLOCK', 'k']<br>
64 - ['U6', 'U5', 't', 'w', 'r', 'x', 'U4', 'g', 's', '/']<br>
65 - ['_', 'c', 'h', 'v', 'a', 'n', 'RSHIFT', 'k', 'N0', 'U9']<br>
66 - ['t', 'g', '/', 'y', 'N-', 'U6', 'd', 'U5', '>', 'N6']<br>
67 - ['h', 'DEL', 'b', 'n', 'j', 'U6', '}', 'u', 'U4', 'w']<br>
68 - ['w', 'U3', 'e', 'TILD', '{', 'y', 'd', 'N-', 'r', 'q']<br>
69 - ['m', '<', 'i', 'j', 'o', 'k', 'UP', 'HOME', 'n', 'DOWN']<br>
70 - ['_', 'BACKSPACE', 'LALT', 'N0', 'LSHIFT', 'b', 'k', 'NENTER', 'c', '{']<br>
71 - ['a', 'd', 'x', 's', 'w', 'z', 'q', 'TILD', 'c', 'L\\']<br>
72 - ['{', 'l', 'o', 'U-', ';', 'F11', '}', 'U+=', 'F12', 'F8']<br>
73 - ['l', 'U-', "'", '{', 'p', 'q', '}', 'END', ';', 'N3']<br>
74 - ['_', 'NOTE', 'RALT', 'LALT', 'ESC', 'U6', 'CTRL', '>', 'PB', 'U9']<br>
75 - ['a', 'q', 'N+', 'TILD', 'N-', '/', 'w', 'U1', 's', 'U2']<br>
76 - ['n', 'h', 'o', 'DEL', 'b', 'PD', 'k', '}', 'R\\', 'j']<br>
77 - ['d', 'U5', 'c', 'h', 'F2', 'y', 'U+=', 'r', 'N2', 'x']<br>
78 - ['_', 'c', 'LALT', 'v', 'N0', 'PU', 'ENTER', '>', 'INS', 'f']<br>
79 - ['i', 'U9', 'U0', 'N4', 'UP', ';', '<', 'l', 'U8', 'o']<br>
80 - ['h', 'DEL', 'n', 'U+=', 'y', 'j', 'm', 'b', 'R\\', 'u']<br>
81 - ['_', 'INS', 'NENTER', 'ENTER', 'LALT', 'RALT', 'R\\', '>', 'BACKSPACE', 'f']<br>
82 - ['t', 'r', 'd', 'U5', 'e', 'g', 'y', '/', '>', 'f']<br>
83 - ['h', 'u', 'y', 'U9', 'i', 'N8', 'b', 'j', 'g', '{']<br>
84 - ['e', 'a', 'w', '<', 'f', 'v', 'N4', '>', "'", 'q']<br>
85 - ['_', 'h', 'n', 'U+=', 'v', 'DEL', 'LALT', 'c', 'b', 'BACKSPACE']<br>
86 - ['d', 'h', 'v', 'y', 'U4', ';', 'r', 'z', 'a', 'w']<br>
87 - ['a', 'N-', 'q', '/', 'TILD', 'PU', '{', 'w', 'N+', 'U1']<br>
88 - ['r', 'c', 'N+', 'f', '/', 'g', ';', 'y', 'd', 'U3']<br>
89 - ['k', 'N4', 'i', 'PD', 'j', 'F7', 'U9', 'l', 'N0', 'PB']<br>
90 - ['h', 'n', '<', 'o', 'l', 'j', 'DEL', '}', 'm', 'R\\']<br>
91 - ['e', 'f', 'r', 'a', 'z', 's', 'd', 'U4', 'U5', 'w']<br>
92 - ['s', 'x', 'e', 'r', 'a', 'w', 'z', 'd', 'TAB', 'F1']<br>
93 - ['a', 's', 'f', 'c', 'v', 'r', 'U3', 'N+', 'x', '>']<br>
94 - ['_', 'CTRL', 'g', 'L\\', 'N0', 'LEFT', 'RALT', 'NOTE', 'R\\', 'LALT']<br>
95 - ['h', 'b', 'v', 'n', 'U+=', '}', 'c', 'DEL', 'j', 'U4']<br>
96 - ['U9', 'i', 'PB', 'U0', 'U8', 'o', 'l', 'PU', 'k', 'F7']<br>
97 - ['ENTER', 'N7', 'n', 'U3', 'CTRL', 'j', 'i', 'NUMLOCK', 'INS', 'BACKSPACE']<br>
98 - ['f', 'd', 'v', 'a', 'r', 'q', 'c', 'L\\', 'w', 'y']<br>
99 - ['_', 'LALT', 'CTRL', 'WINKEY', 'LSHIFT', 'CAPSLOCK', 'ENTER', 'w', 'RALT', 'v']<br>
100 - ['t', 'U5', 'r', 'd', 'U6', 'u', '>', 'h', 'N-', 'N5']<br>
101 - ['h', 'u', 'PD', 'END', 't', 'j', 'g', '}', 'F6', 'N8']<br>
102 - ['f', 'w', 'e', 'd', 't', 'PU', 'BACKSPACE', "'", ';', 'c']<br>
103 - ['j', 'm', 'n', 'HOME', 'k', 'R\\', 'o', 'NUMLOCK', 'N1', 'UP']<br>
