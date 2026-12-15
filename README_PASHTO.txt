RIHAN GOLD ROBOT — نسخه 0.5 (Source Project)

دا د Android کنټرول اپ، FastAPI سرور، او MT5 Expert Advisor د سرچینې پروژه ده.

مهم:
- دا ZIP د APK فایل نه دی.
- د MT5 اصلي EA باید په Windows MT5 کې روان وي، خو موبایل یوازې کنټرول او څارنه کوي.
- که Windows کمپیوټر تل فعال نه وي، د 24/7 لپاره Windows VPS ته اړتیا ده.
- دا نسخه لا په MetaEditor/Android Studio کې نه ده Compile او نه په Demo حساب کې ازمویل شوې.
- تر ازموینې مخکې په واقعي/Prop حساب کې مه چلوئ.
- EA د EMA کراس + RSI فلټر + ATR Stop Loss ستراتیژي لري؛ ګټه نه تضمینوي.
- د EA ابتدايي خطر 2% فی معامله او ورځنی تاوان حد 2% دی؛ دا لوړ خطر دی او یوازې په Demo کې یې وازمویئ. د EA inputs کې بدلېدای شي.
- د حساب پاسورډ په اپ یا سرور کې مه لیکئ او له چا سره یې مه شریکوئ.

د فایلونو جوړښت:
android/  — د Android Studio پروژه
server/   — د کنټرول API سرور
mt5/      — د MT5 Expert Advisor

د کار عمومي طریقه:
1) د server فولډر په خوندي Windows VPS/کمپیوټر کې اجرا کړئ.
2) د HTTPS reverse proxy او قوي API token تنظیم کړئ. عام انټرنېټ ته HTTP مه پرانیزئ.
3) په MT5 کې MetaEditor خلاص کړئ، mt5/RihanGoldRobot.mq5 د MQL5/Experts فولډر ته کاپي او Compile کړئ.
4) EA په XAUUSD چارټ، M15 timeframe کې واچوئ. AutoTrading یوازې د Demo ازموینې لپاره فعال کړئ.
5) په Android Studio کې android فولډر خلاص، Build > Build APK(s) ووهئ.
6) په اپ کې د سرور HTTPS URL، API token او Instance ID (مثلاً account-1) ولیکئ.
7) د EA په Inputs کې هم هماغه Instance ID او API token ورکړئ.

امنیت:
- API token اوږد، تصادفي او شخصي وساتئ.
- د API سرور ته یوازې HTTPS له لارې وصل شئ.
- د سرور firewall کې لاسرسی محدود کړئ.
- هر MT5 ټرمینل ته بېل Instance ID ورکړئ.
- دا Starter project دی؛ د Live کارونې لپاره security review، persistence backup، monitoring او Demo forward-test اړین دي.
