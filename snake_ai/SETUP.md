# snake_ai — התקנה והרצה (Windows)

סנייק בלמידת חיזוק: משחק `pygame` עטוף בסביבת `gymnasium`,
מאומן עם `stable-baselines3` (PPO).

## דרישה מקדימה
התקן **Python 3.12** מהאתר הרשמי: https://www.python.org/downloads/
בזמן ההתקנה סמן את התיבה **"Add Python to PATH"**. זה הכלי היחיד שצריך.

## התקנה (פעם אחת)
פתח **CMD** בתיקייה הזו והרץ:

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## הרצה
כשהסביבה פעילה (מופיע `(.venv)` בתחילת השורה):

```bat
python manual_play.py    :: לשחק בעצמך (חיצים / WASD, R = איפוס)
python train.py          :: אימון סוכן PPO -> שומר snake_model.zip
python play.py           :: לצפות בסוכן המאומן (דורש snake_model.zip מ-train.py)
```

בכל פתיחת חלון CMD חדש, הפעל קודם את הסביבה:
```bat
.venv\Scripts\activate
```

## הערות
- נפתח **חלון pygame** (צריך מסך). `play.py` דורש שתריץ קודם את `train.py`
  כדי לייצר את הקובץ `snake_model.zip`.
- מותקן `torch` (דרך stable-baselines3); ההתקנה הראשונה היא הורדה גדולה יחסית.
