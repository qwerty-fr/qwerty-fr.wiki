Edit `C:\Program Files (x86)\Microsoft Keyboard Layout Creator 1.4\inc\kbd.h` and do the following changes:

```diff
@@ -1031,7 +1031,7 @@
 *     | code | | type 1 | type 2 | type 3 | type 4 | type 5 | type 6 |
 \****+-------+-+--------+--------+--------+--------+--------+--------+******/
 #define T00 _EQ(                           _none_                    )
-#define T01 _EQ(                           ESCAPE                    )
+#define T01 _EQ(                           CAPITAL                   )
 #define T02 _EQ(                           '1'                       )
 #define T03 _EQ(                           '2'                       )
 #define T04 _EQ(                           '3'                       )
@@ -1088,7 +1088,7 @@
 #define T37 _EQ(                           MULTIPLY                  )
 #define T38 _EQ(                           LMENU                     )
 #define T39 _EQ(                           ' '                       )
-#define T3A _EQ(                           CAPITAL                   )
+#define T3A _EQ(                           ESCAPE                    )
 #define T3B _EQ(                           F1                        )
 #define T3C _EQ(                           F2                        )
 #define T3D _EQ(                           F3                        )
```