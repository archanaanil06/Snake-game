"""Classic Snake game using only Python's standard library (tkinter).

Controls:
    Arrow keys / WASD  - move
    Space              - pause / resume
    R                  - restart
    Esc                - quit
"""

import os
import random
import tkinter as tk

CELL = 20
COLS = 30
ROWS = 20
WIDTH = CELL * COLS
HEIGHT = CELL * ROWS
START_DELAY = 140      # milliseconds per move at the start
MIN_DELAY = 60         # fastest speed
SPEEDUP = 3            # ms faster for every food eaten
HIGHSCORE_FILE = os.path.join(os.path.dirname(os.path.abspath(__file__)), "highscore.txt")

BG = "#1e1e2e"
GRID = "#262637"
SNAKE_HEAD = "#a6e3a1"
SNAKE_BODY = "#40a02b"
FOOD = "#f38ba8"
TEXT = "#cdd6f4"

DIRECTIONS = {
    "Up": (0, -1), "w": (0, -1),
    "Down": (0, 1), "s": (0, 1),
    "Left": (-1, 0), "a": (-1, 0),
    "Right": (1, 0), "d": (1, 0),
}


def load_highscore():
    try:
        with open(HIGHSCORE_FILE) as f:
            return int(f.read().strip())
    except (OSError, ValueError):
        return 0


def save_highscore(value):
    try:
        with open(HIGHSCORE_FILE, "w") as f:
            f.write(str(value))
    except OSError:
        pass


class SnakeGame:
    def __init__(self, root):
        self.root = root
        root.title("Snake")
        root.resizable(False, False)

        self.label = tk.Label(root, text="", font=("Helvetica", 14, "bold"),
                              bg=BG, fg=TEXT, anchor="w", padx=10, pady=6)
        self.label.pack(fill="x")
        self.canvas = tk.Canvas(root, width=WIDTH, height=HEIGHT,
                                bg=BG, highlightthickness=0)
        self.canvas.pack()

        self.high_score = load_highscore()
        root.bind("<Key>", self.on_key)
        self.new_game()

    # ---------- game state ----------
    def new_game(self):
        cx, cy = COLS // 2, ROWS // 2
        self.snake = [(cx, cy), (cx - 1, cy), (cx - 2, cy)]
        self.direction = (1, 0)
        self.pending_direction = self.direction
        self.score = 0
        self.delay = START_DELAY
        self.paused = False
        self.game_over = False
        self.food = self.place_food()
        if hasattr(self, "job") and self.job:
            self.root.after_cancel(self.job)
        self.draw()
        self.job = self.root.after(self.delay, self.tick)

    def place_food(self):
        free = [(x, y) for x in range(COLS) for y in range(ROWS)
                if (x, y) not in self.snake]
        return random.choice(free) if free else None

    # ---------- input ----------
    def on_key(self, event):
        key = event.keysym
        if key == "Escape":
            self.root.destroy()
        elif key.lower() == "r":
            self.new_game()
        elif key == "space" and not self.game_over:
            self.paused = not self.paused
            self.draw()
        else:
            k = key if key in DIRECTIONS else key.lower()
            if k in DIRECTIONS:
                dx, dy = DIRECTIONS[k]
                cur_dx, cur_dy = self.direction
                # Disallow reversing straight into yourself
                if (dx, dy) != (-cur_dx, -cur_dy):
                    self.pending_direction = (dx, dy)

    # ---------- main loop ----------
    def tick(self):
        if self.game_over:
            return
        if not self.paused:
            self.step()
        self.draw()
        if not self.game_over:
            self.job = self.root.after(self.delay, self.tick)

    def step(self):
        self.direction = self.pending_direction
        hx, hy = self.snake[0]
        dx, dy = self.direction
        new_head = (hx + dx, hy + dy)

        hit_wall = not (0 <= new_head[0] < COLS and 0 <= new_head[1] < ROWS)
        hit_self = new_head in self.snake[:-1]
        if hit_wall or hit_self:
            self.end_game()
            return

        self.snake.insert(0, new_head)
        if new_head == self.food:
            self.score += 10
            self.delay = max(MIN_DELAY, self.delay - SPEEDUP)
            self.food = self.place_food()
            if self.food is None:      # board full: you win
                self.end_game()
        else:
            self.snake.pop()

    def end_game(self):
        self.game_over = True
        if self.score > self.high_score:
            self.high_score = self.score
            save_highscore(self.high_score)

    # ---------- drawing ----------
    def draw(self):
        c = self.canvas
        c.delete("all")

        for x in range(0, WIDTH, CELL):
            c.create_line(x, 0, x, HEIGHT, fill=GRID)
        for y in range(0, HEIGHT, CELL):
            c.create_line(0, y, WIDTH, y, fill=GRID)

        if self.food:
            fx, fy = self.food
            c.create_oval(fx * CELL + 3, fy * CELL + 3,
                          (fx + 1) * CELL - 3, (fy + 1) * CELL - 3,
                          fill=FOOD, outline="")

        for i, (x, y) in enumerate(self.snake):
            c.create_rectangle(x * CELL + 1, y * CELL + 1,
                               (x + 1) * CELL - 1, (y + 1) * CELL - 1,
                               fill=SNAKE_HEAD if i == 0 else SNAKE_BODY, outline="")

        self.label.config(text=f"Score: {self.score}    Best: {self.high_score}")

        if self.game_over:
            self.overlay("GAME OVER", "Press R to play again")
        elif self.paused:
            self.overlay("PAUSED", "Press Space to resume")

    def overlay(self, title, subtitle):
        self.canvas.create_text(WIDTH / 2, HEIGHT / 2 - 14, text=title,
                                fill=TEXT, font=("Helvetica", 30, "bold"))
        self.canvas.create_text(WIDTH / 2, HEIGHT / 2 + 24, text=subtitle,
                                fill=TEXT, font=("Helvetica", 14))


def main():
    root = tk.Tk()
    SnakeGame(root)
    root.mainloop()


if __name__ == "__main__":
    main()
