# ============================================
# קובץ: rl/snake_env.py
# נושא: חיבור המשחק (pygame) למודל למידת חיזוק (Reinforcement Learning)
#
# למה צריך את הקובץ הזה?
# המשחק SnakeGame כתוב ב-pygame. הוא יודע לצייר ולנהל חוקים, אבל ספריות RL
# (כמו Stable-Baselines3) מצפות לעבוד מול "סביבה" סטנדרטית לפי ממשק Gymnasium.
#
# לכן אנחנו יוצרים מחלקה SnakeEnv שיורשת מ-gym.Env ומממשת שני דברים מרכזיים:
# 1) reset()  - מתחיל משחק חדש ומחזיר מצב התחלתי (observation)
# 2) step(a)  - מבצע פעולה אחת, מתקדם במשחק צעד אחד, ומחזיר:
#               observation חדש, reward, done, truncated, info
#
# זהו "המתרגם" בין המודל לבין המשחק:
# מודל → action מספרי → SnakeEnv → פונקציית תנועה במשחק
# משחק → state/reward/done → SnakeEnv → מודל
#
# מושגים חשובים:
# - action_space: מגדיר אילו פעולות המודל יכול לבחור (כאן 4 כיוונים)
# - observation_space: מגדיר איך נראה המצב שהמודל מקבל (כאן וקטור בגודל 4)
# - reward: מספר שמייצג כמה הצעד היה טוב/רע למטרה
# - done: האם המשחק נגמר (Collision / Game Over)
# ============================================

# מייבאים את Gymnasium (תקן לסביבות RL) ואת spaces להגדרת מרחבי פעולה/תצפית.
import gymnasium as gym
from gymnasium import spaces

# numpy משמש אותנו לייצוג המצב (observation) כמערך מספרי,
# זה הפורמט הסטנדרטי שספריות RL אוהבות לקבל.
import numpy as np


# SnakeEnv היא הסביבה (Environment) של ה-RL.
# היא יורשת מ-gym.Env ולכן חייבת לממש reset() ו-step().
class SnakeEnv(gym.Env):

    # metadata הוא שדה סטנדרטי ב-Gym שמאפשר להצהיר אילו מצבי תצוגה קיימים.
    # כאן אנחנו מציינים שיש render_mode מסוג "human" (חלון pygame),
    # וגם אפשרות None (בלי ציור).
    metadata = {"render_modes": ["human", None]}
    total_step=0
    # __init__ נקראת כאשר יוצרים את הסביבה.
    # game: מופע של SnakeGame (המשחק עצמו)
    # render: האם לצייר בזמן אמת בזמן step (טוב להדגמה, מאט אימון)
    def __init__(self, game, render: bool = False):
        # שמירת המשחק בתוך הסביבה, כדי שנוכל לקרוא לו ולהפעיל אותו.
        self.game = game

        # דגל שמחליט אם בכל צעד נצייר את המשחק על המסך.
        self.render_enabled = render

        # action_space מגדיר את מספר הפעולות האפשריות.
        # spaces.Discrete(4) אומר: פעולה היא מספר שלם מתוך {0,1,2,3}
        # אנחנו ממפים כל מספר לכיוון תנועה במשחק.
        self.action_space = spaces.Discrete(4)

        # observation_space מגדיר את מבנה המצב שהמודל יקבל.
        # כאן בחרנו מצב פשוט מאוד בגודל 4:
        # [head_x, head_y, food_x, food_y]
        #
        # low=0, high=20: טווחי הערכים המשוערים (כי הגריד הוא 20x20).
        # shape=(4,): וקטור באורך 4
        # dtype=np.float32: סוג מספרי נפוץ במודלים.
        self.observation_space = spaces.Box(
            low=0, high=25, shape=(4,), dtype=np.float32
        )

        # מונים ללוג/תצוגה (לא חובה, אבל נחמד ללמידה ולדיבוג):
        # episode: מספר המשחקים שהתחלנו
        # steps: כמה צעדים עשינו במשחק הנוכחי
        self.episode = 0
        self.steps = 0
       

    # reset מתחיל אפיזודה חדשה.
    # Gymnasium מצפה שנחזיר (observation, info)
    # seed/options הם פרמטרים סטנדרטיים של Gym.
    def reset(self, seed=None, options=None):
        # קוראים ל-reset של המחלקה הבסיסית של Gym (סטנדרט).
        super().reset(seed=seed)

        # מאפסים את המשחק (נחש בתחלה, אוכל חדש, score=0, game_over=False וכו').
        self.game.reset()

        # מגדילים מונה אפיזודות ומאפסים מונה צעדים.
        self.episode += 1
        self.steps = 0

        # לוקחים מצב התחלתי מהמשחק ומחזירים אותו כ-numpy array.
        obs = np.array(self.game.get_state(), dtype=np.float32)

        # info הוא מילון למידע נוסף (כאן לא צריך, אז מחזירים {}).
        return obs, {}

    # step מבצע צעד אחד בסביבה.
    # הוא מקבל פעולה (action) ומחזיר:
    # obs חדש, reward, terminated, truncated, info
    #
    # אצלנו:
    # - terminated = done (game over)
    # - truncated = False (לא עוצרים בגלל זמן/מגבלה טכנית)
    def step(self, action):

        # כאן אנחנו ממירים את הפעולה המספרית לפעולה במשחק.
        # זה החיבור המרכזי: action -> move_*()
        #
        # אפשר לחשוב על זה כמו "API פעולות":
        # המודל לא יודע איך המשחק עובד - הוא רק אומר מספר.
        if action == 0:
            self.game.move_left()
        elif action == 1:
            self.game.move_right()
        elif action == 2:
            self.game.move_up()
        elif action == 3:
            self.game.move_down()

        # לאחר שבחרנו כיוון, אנחנו מקדמים את המשחק צעד אחד (תנועה, בדיקות, אוכל וכו').
        self.game.update()

        # מגדילים מונה צעדים, כדי שנוכל להציג/לעקוב.
        self.steps += 1
        SnakeEnv.total_step += 1
        # קוראים את המצב החדש מהמשחק.
        obs = np.array(self.game.get_state(), dtype=np.float32)

        # קוראים את התגמול עבור הצעד האחרון.
        # בפועל, SnakeGame.update() קבע את last_reward לפי מה שקרה:
        # +1 אם אכל אוכל, -1 אם מת, -0.01 אחרת.
        reward = self.game.get_reward()

        # האם המשחק נגמר? (התנגשות בקיר/בגוף)
        done = self.game.is_done()

        # אם רוצים לראות בזמן אמת (למשל בזמן אימון),
        # נציג גם Overlay עם פרטים על האימון.
        if self.render_enabled:
            # overlay_lines הוא "טקסטים" שהמשחק מצייר בפינה.
            self.game.overlay_lines = [
                f"Episode: {self.episode}",
                f"Steps: {self.steps}",
                f"Total Steps: {SnakeEnv.total_step}",
                f"Last reward: {reward:.2f}",
            ]
            # render() מצייר את המשחק ומעבד אירועים כדי שהחלון לא יקפא.
            self.game.render()

        # מחזירים פורמט סטנדרטי של Gymnasium:
        # (obs, reward, terminated, truncated, info)
        #
        # terminated = done (נגמר באמת לפי חוקי המשחק)
        # truncated = False (לא נגמר בגלל time limit)
        # info = {} (אין מידע נוסף כרגע)
        return obs, reward, done, False, {}

    # close נקרא בסיום כדי לשחרר משאבים.
    def close(self):
        # סוגרים את pygame בצורה תקינה.
        self.game.close()
        # סוגרים גם את הסביבה הבסיסית של Gym.
        super().close()
