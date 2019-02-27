After you generated a model, the classification attack is used to classify the keystrokes in some file.
For example, if you have a model that was trained for the victim's keyboard and you have another file with unknown keystrokes you can use the Acoustic keylogger to classify those keystrokes.
run:
`python3.7 classification_attack.py --target_file <target file> --model_file <model file>`

For example, we did this attack on the recordings of the text that is written on the ring from Lord of the rings.
We got the following output:

`python3.7 classification_attack.py --target_file ../samples/k260_target/target_3.wav --model_file ../model_for_disk`
`processing ../samples/k260_target/target_3.wav`
`/home/yossigor/Technion/security_project/AcousticKeylogger/Listener.py:23: UserWarning: Given audio is mono`
  `warnings.warn('Given audio is mono')`
`Listening completed`
`DISPATCHER:processing data...`
`Dispatching completed`
`File processing completed`
`0 - ['o', 'U-', 'U0', 'i', 'p', 'U9', 'k', '}', 'u', 'HOME']`
`1 - ['b', 'n', '}', 'k', 'R\\', 'h', 'LEFT', '<', 'm', 'o']`
`2 - ['U3', 'a', 'F3', '/', 'F2', 'L\\', 'U2', 'd', 'U1', 'z']`
`3 - ['_', 'LSHIFT', 'U9', 'h', 'n', 'U6', 'o', 'b', 'v', 'DEL']`
`4 - ['U5', 'y', 'r', 'TILD', 'g', 'N-', 'w', 'd', 'N+', 'q']`
`5 - ['i', 'U0', 'U9', '<', 'N4', 'U-', 'p', 'k', 'l', 'u']`
`6 - ['u', 'U6', 'g', 'w', 'c', 'f', 'RIGHT', 'y', 'F4', 't']`
`7 - ['g', 'a', 'f', 'd', 'w', '/', 'r', 'q', 'N+', 's']`
`8 - ['_', 'n', 'h', 'c', ';', 'b', 'LSHIFT', 'N+', 'v', 'N*']`
`9 - ['/', 'r', 't', 'g', 'd', 'INS', 'N-', 'y', 'U5', 'l']`
`10 - ['U0', 'N4', ';', '{', 'o', 'U-', 'U9', 'PB', 'NOTE', 'l']`
`11 - ['_', 'WINKEY', 'g', 'INS', 'HOME', 'RALT', 'CTRL', 'BACKSPACE', 'ENTER', 'PS']`
`12 - ['r', 'ESC', 'TILD', 'y', 'U1', 'a', '/', 'U5', 'N-', ';']`
`13 - ['U9', 'u', 'F12', 'PS', 'n', 'SL', 'U8', 'm', 'h', 'F7']`
`14 - [';', 'U-', 'U+=', "'", 'o', 'l', 'N*', '>', 'p', '{']`
`15 - ['q', 'e', 'y', 'N-', '/', 'a', 'r', 'U2', '>', 's']`
`16 - ['_', 'ENTER', 'LEFT', 'RALT', 'NOTE', 'CTRL', 'LALT', '>', 'c', 'UP']`
`17 - ['t', 'y', 'U5', 'U4', 'N6', 'U3', 'U2', '>', 'F2', 'U8']`
`18 - ['h', 'y', 'U5', 'n', 'F5', 'j', 'v', 'u', 'PD', 'F4']`
`19 - ['/', 'N-', 'y', 'q', 'w', '>', 'g', '{', 'd', 'r']`
`20 - ['m', 'k', 'o', 'U9', 'i', 'UP', 'n', 'j', 'N7', 'DOWN']`
`21 - ['RALT', '_', 'N+', 'ESC', 'NOTE', '>', 'LALT', 'q', 'RIGHT', 'w']`
`22 - ['a', 'q', 'N+', 'N-', 'w', 'd', '{', 's', 'U3', '/']`
`23 - ['l', ';', '>', 'F11', '{', 'U-', 'p', 'F10', 'F12', '/']`
`24 - ['p', "'", 'U-', '{', 'q', 'N-', 'l', '}', 'PU', '>']`
`25 - ['RALT', '_', 'LALT', 'ENTER', 'INS', 'HOME', 'CTRL', 'NOTE', 'g', 'f']`
`26 - ['U0', 'o', 'F8', 'F9', 'U9', 'F11', 'ESC', 'p', 'SL', 'F10']`
`27 - ['n', 'h', 'j', 'b', 'o', 'NUMLOCK', 'y', 'U+=', 'DEL', 'N7']`
`28 - ['U5', 'e', 'ESC', 'w', 'a', 'N-', 'z', 's', "'", 'r']`
`29 - ['_', 'INS', 'N+', 'CTRL', 'NOTE', 'v', 'c', 'f', 'PS', 'ENTER']`
`30 - ['r', 'y', 'g', 'TILD', 'U5', 'e', 'q', 'ESC', 't', 'v']`
`31 - ['i', '<', 'u', 'm', 'U9', 'UP', 'k', 'o', '>', 'F7']`
`32 - ['n', 'h', 'b', 'u', 'k', 'R\\', 'y', '<', 'N0', 'm']`
`33 - ['a', 'N-', 'g', ';', '/', 'U4', 'U2', 'w', 'c', 'q']`
`34 - ['_', 'DEL', 'h', 'U+=', 'n', 'LSHIFT', 'o', 'R\\', 'j', 'LALT']`
`35 - ['y', 'r', 'f', 't', 'U5', 'a', 'N-', 'N6', 'v', 'U4']`
`36 - ['U-', 'o', 'U0', '{', ';', 'U9', "'", '}', 'u', 'U+=']`
`37 - ['_', 'g', 'LALT', 'v', 'F5', 'F6', 'c', 'CTRL', 'U4', 'INS']`
`38 - ['f', 'L\\', 'c', 'd', 'w', 'g', '}', 'v', 't', 'F5']`
`39 - ['U9', 'i', 'o', 'U0', 'U8', 'u', 'END', 'PU', 'l', 'DOWN']`
`40 - ['j', 'n', 'U7', 'o', 'U-', 'k', 'u', 'm', 'DEL', 'l']`
`41 - ['a', 'L\\', 'N-', '/', 'd', 'TILD', 'w', 'N3', 'q', 'r']`
`42 - ['_', 'c', 'INS', 'U6', 'ENTER', 'F5', 'F9', 'PU', 'n', 'LALT']`
`43 - ['U5', 'U6', 'r', 't', 'U4', 'y', 'N5', 'U7', 'd', '>']`
`44 - ['h', 'n', 'U3', 'j', 'U6', 'u', 'y', 'v', 'U4', 'DEL']`
`45 - ['f', 'N*', 'NENTER', 'U3', 'd', 'R\\', 'c', 'b', 'N4', 'y']`
`46 - ['m', '<', '>', 'F12', 'o', 'N4', 'i', 'k', 'PU', 'NUMLOCK']`
`47 - ['CTRL', 'l', 'SL', 'q', 'NOTE', 'F5', 'N+', 'U4', 'NENTER', 'U8']`
`48 - ['o', 'U0', 'U-', '}', 'm', 'n', 'R\\', '{', 'LEFT', 'U9']`
`49 - ['h', 'n', 'm', 'j', 'F10', 'DEL', 'k', 'u', 'NUMLOCK', '}']`
`50 - ['g', 'a', 'r', '/', 'e', '}', '{', 'q', ';', 'R\\']`
`51 - ['_', 'h', 'LALT', 'DEL', 'v', 'RSHIFT', 'n', 'c', 'U+=', 'LSHIFT']`
`52 - ['N-', 'w', 'U5', 'r', 't', 'y', 'g', 'q', '/', 'TILD']`
`53 - ['k', 'i', 'U0', 'U9', '<', 'y', 'U7', 'HOME', '>', '/']`
`54 - ['n', 'j', 'NUMLOCK', 'i', 'h', 'o', 'DEL', '{', 'u', 'INS']`
`55 - ['a', '{', 'q', '/', 'LCTRL', 'N6', 'N-', 'p', 'L\\', 'w']`
`56 - ['_', 'v', 'h', 'BACKSPACE', 'j', 'U0', 'RSHIFT', 'b', 'F8', 'LALT']`
`57 - ['t', 'y', 'U5', 'U4', 'U6', 'x', 'L\\', 'w', 'a', 'z']`
`58 - ['U0', 'U-', 'o', 'DEL', 'N+', 'PB', '{', 'U9', 'R\\', 'PS']`
`59 - ['_', 'N-', 'R\\', 'LALT', '/', 'INS', 'w', 'HOME', 'c', 'ENTER']`
`60 - ['R\\', 'h', '}', '{', 'a', 'BACKSPACE', 'y', 'N-', 'LALT', 'w']`
`61 - ['r', 'y', 'g', '/', '>', 'N-', 'U5', 'q', 'w', 'c']`
`62 - ['i', 'U9', 'U0', 'U8', 'N4', '/', '<', ';', 'o', 'm']`
`63 - ['n', 'j', 'R\\', 'm', 'i', 'h', 'b', 'F12', 'NUMLOCK', 'k']`
`64 - ['U6', 'U5', 't', 'w', 'r', 'x', 'U4', 'g', 's', '/']`
`65 - ['_', 'c', 'h', 'v', 'a', 'n', 'RSHIFT', 'k', 'N0', 'U9']`
`66 - ['t', 'g', '/', 'y', 'N-', 'U6', 'd', 'U5', '>', 'N6']`
`67 - ['h', 'DEL', 'b', 'n', 'j', 'U6', '}', 'u', 'U4', 'w']`
`68 - ['w', 'U3', 'e', 'TILD', '{', 'y', 'd', 'N-', 'r', 'q']`
`69 - ['m', '<', 'i', 'j', 'o', 'k', 'UP', 'HOME', 'n', 'DOWN']`
`70 - ['_', 'BACKSPACE', 'LALT', 'N0', 'LSHIFT', 'b', 'k', 'NENTER', 'c', '{']`
`71 - ['a', 'd', 'x', 's', 'w', 'z', 'q', 'TILD', 'c', 'L\\']`
`72 - ['{', 'l', 'o', 'U-', ';', 'F11', '}', 'U+=', 'F12', 'F8']`
`73 - ['l', 'U-', "'", '{', 'p', 'q', '}', 'END', ';', 'N3']`
`74 - ['_', 'NOTE', 'RALT', 'LALT', 'ESC', 'U6', 'CTRL', '>', 'PB', 'U9']`
`75 - ['a', 'q', 'N+', 'TILD', 'N-', '/', 'w', 'U1', 's', 'U2']`
`76 - ['n', 'h', 'o', 'DEL', 'b', 'PD', 'k', '}', 'R\\', 'j']`
`77 - ['d', 'U5', 'c', 'h', 'F2', 'y', 'U+=', 'r', 'N2', 'x']`
`78 - ['_', 'c', 'LALT', 'v', 'N0', 'PU', 'ENTER', '>', 'INS', 'f']`
`79 - ['i', 'U9', 'U0', 'N4', 'UP', ';', '<', 'l', 'U8', 'o']`
`80 - ['h', 'DEL', 'n', 'U+=', 'y', 'j', 'm', 'b', 'R\\', 'u']`
`81 - ['_', 'INS', 'NENTER', 'ENTER', 'LALT', 'RALT', 'R\\', '>', 'BACKSPACE', 'f']`
`82 - ['t', 'r', 'd', 'U5', 'e', 'g', 'y', '/', '>', 'f']`
`83 - ['h', 'u', 'y', 'U9', 'i', 'N8', 'b', 'j', 'g', '{']`
`84 - ['e', 'a', 'w', '<', 'f', 'v', 'N4', '>', "'", 'q']`
`85 - ['_', 'h', 'n', 'U+=', 'v', 'DEL', 'LALT', 'c', 'b', 'BACKSPACE']`
`86 - ['d', 'h', 'v', 'y', 'U4', ';', 'r', 'z', 'a', 'w']`
`87 - ['a', 'N-', 'q', '/', 'TILD', 'PU', '{', 'w', 'N+', 'U1']`
`88 - ['r', 'c', 'N+', 'f', '/', 'g', ';', 'y', 'd', 'U3']`
`89 - ['k', 'N4', 'i', 'PD', 'j', 'F7', 'U9', 'l', 'N0', 'PB']`
`90 - ['h', 'n', '<', 'o', 'l', 'j', 'DEL', '}', 'm', 'R\\']`
`91 - ['e', 'f', 'r', 'a', 'z', 's', 'd', 'U4', 'U5', 'w']`
`92 - ['s', 'x', 'e', 'r', 'a', 'w', 'z', 'd', 'TAB', 'F1']`
`93 - ['a', 's', 'f', 'c', 'v', 'r', 'U3', 'N+', 'x', '>']`
`94 - ['_', 'CTRL', 'g', 'L\\', 'N0', 'LEFT', 'RALT', 'NOTE', 'R\\', 'LALT']`
`95 - ['h', 'b', 'v', 'n', 'U+=', '}', 'c', 'DEL', 'j', 'U4']`
`96 - ['U9', 'i', 'PB', 'U0', 'U8', 'o', 'l', 'PU', 'k', 'F7']`
`97 - ['ENTER', 'N7', 'n', 'U3', 'CTRL', 'j', 'i', 'NUMLOCK', 'INS', 'BACKSPACE']`
`98 - ['f', 'd', 'v', 'a', 'r', 'q', 'c', 'L\\', 'w', 'y']`
`99 - ['_', 'LALT', 'CTRL', 'WINKEY', 'LSHIFT', 'CAPSLOCK', 'ENTER', 'w', 'RALT', 'v']`
`100 - ['t', 'U5', 'r', 'd', 'U6', 'u', '>', 'h', 'N-', 'N5']`
`101 - ['h', 'u', 'PD', 'END', 't', 'j', 'g', '}', 'F6', 'N8']`
`102 - ['f', 'w', 'e', 'd', 't', 'PU', 'BACKSPACE', "'", ';', 'c']`
`103 - ['j', 'm', 'n', 'HOME', 'k', 'R\\', 'o', 'NUMLOCK', 'N1', 'UP']`
  