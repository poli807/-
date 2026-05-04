import tkinter as tk
from tkinter import ttk, messagebox
import random
import json
import os
from datetime import datetime

# Файлы для хранения истории
HISTORY_FILE = "history.json"

# Предопределённые цитаты
DEFAULT_QUOTES = [
    {"text": "Будь собой; все остальные роли уже заняты.", "author": "Оскар Уайльд", "topic": "Жизнь"},
    {"text": "Жизнь — это то, что с тобой происходит, пока ты строишь планы.", "author": "Джон Леннон", "topic": "Жизнь"},
    {"text": "Успех — это идти от неудачи к неудаче, не теряя энтузиазма.", "author": "Уинстон Черчилль", "topic": "Мотивация"},
    {"text": "Знание — сила.", "author": "Фрэнсис Бэкон", "topic": "Знание"},
    {"text": "Секрет продвижения вперед — начать.", "author": "Марк Твен", "topic": "Мотивация"},
]

class QuoteApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Quote Generator")
        self.root.geometry("800x500")

        # Список цитат (предопределённые + добавляемые)
        self.quotes = DEFAULT_QUOTES.copy()

        # История сгенерированных цитат
        self.history = self.load_history()

        # UI
        self.create_widgets()
        self.update_filter_options()
        self.refresh_history_list()

        # Сохранение при закрытии
        self.root.protocol("WM_DELETE_WINDOW", self.on_closing)

    def create_widgets(self):
        # Верхняя панель — сгенерированная цитата и кнопка
        top_frame = ttk.Frame(self.root)
        top_frame.pack(fill="x", padx=10, pady=10)

        self.quote_text = tk.Text(top_frame, height=4, wrap="word", state="disabled", bg="#f7f7f7")
        self.quote_text.pack(side="left", fill="x", expand=True, padx=(0,10))

        right_top = ttk.Frame(top_frame)
        right_top.pack(side="right", fill="y")

        gen_button = ttk.Button(right_top, text="Сгенерировать цитату", command=self.generate_quote)
        gen_button.pack(fill="x", pady=(0,5))

        save_history_btn = ttk.Button(right_top, text="Сохранить историю сейчас", command=self.save_history)
        save_history_btn.pack(fill="x")

        # Средняя панель — добавление новой цитаты
        mid_frame = ttk.LabelFrame(self.root, text="Добавить новую цитату")
        mid_frame.pack(fill="x", padx=10, pady=5)

        ttk.Label(mid_frame, text="Текст:").grid(row=0, column=0, sticky="e", padx=5, pady=3)
        self.entry_text = tk.Text(mid_frame, height=3, width=60)
        self.entry_text.grid(row=0, column=1, padx=5, pady=3, sticky="w")

        ttk.Label(mid_frame, text="Автор:").grid(row=1, column=0, sticky="e", padx=5, pady=3)
        self.entry_author = ttk.Entry(mid_frame, width=40)
        self.entry_author.grid(row=1, column=1, sticky="w", padx=5, pady=3)

        ttk.Label(mid_frame, text="Тема:").grid(row=2, column=0, sticky="e", padx=5, pady=3)
        self.entry_topic = ttk.Entry(mid_frame, width=40)
        self.entry_topic.grid(row=2, column=1, sticky="w", padx=5, pady=3)

        add_button = ttk.Button(mid_frame, text="Добавить цитату", command=self.add_quote)
        add_button.grid(row=3, column=1, sticky="w", padx=5, pady=5)

        # Нижняя панель — фильтры и история
        bottom_frame = ttk.Frame(self.root)
        bottom_frame.pack(fill="both", expand=True, padx=10, pady=5)

        filter_frame = ttk.Frame(bottom_frame)
                filter_frame.pack(fill="x", pady=(0,5))

        ttk.Label(filter_frame, text="Фильтр по автору:").pack(side="left", padx=(0,5))
        self.author_var = tk.StringVar()
        self.author_combo = ttk.Combobox(filter_frame, textvariable=self.author_var, state="readonly")
        self.author_combo.pack(side="left", padx=(0,10))
        self.author_combo.bind("<<ComboboxSelected>>", lambda e: self.refresh_history_list())

        ttk.Label(filter_frame, text="Фильтр по теме:").pack(side="left", padx=(0,5))
        self.topic_var = tk.StringVar()
        self.topic_combo = ttk.Combobox(filter_frame, textvariable=self.topic_var, state="readonly")
        self.topic_combo.pack(side="left", padx=(0,10))
        self.topic_combo.bind("<<ComboboxSelected>>", lambda e: self.refresh_history_list())

        clear_filters_btn = ttk.Button(filter_frame, text="Сбросить фильтры", command=self.reset_filters)
        clear_filters_btn.pack(side="left")

        history_frame = ttk.Frame(bottom_frame)
        history_frame.pack(fill="both", expand=True)

        self.history_listbox = tk.Listbox(history_frame)
        self.history_listbox.pack(side="left", fill="both", expand=True)
        self.history_listbox.bind("<Double-Button-1>", self.on_history_double_click)

        scrollbar = ttk.Scrollbar(history_frame, orient="vertical", command=self.history_listbox.yview)
        scrollbar.pack(side="right", fill="y")
        self.history_listbox.config(yscrollcommand=scrollbar.set)

    def generate_quote(self):
        if not self.quotes:
            messagebox.showwarning("Нет цитат", "Список цитат пуст.")
            return
        q = random.choice(self.quotes)
        display = f""{q['text']}"\n— {q['author']} ({q['topic']})"
        self.quote_text.config(state="normal")
        self.quote_text.delete("1.0", "end")
        self.quote_text.insert("1.0", display)
        self.quote_text.config(state="disabled")

        # Добавить в историю
        entry = {
            "text": q["text"],
            "author": q["author"],
            "topic": q["topic"],
            "time": datetime.now().isoformat(timespec='seconds')
        }
        self.history.insert(0, entry)  # новее вверху
        self.refresh_history_list()

    def add_quote(self):
        text = self.entry_text.get("1.0", "end").strip()
        author = self.entry_author.get().strip()
        topic = self.entry_topic.get().strip()

        # Валидация
        if not text:
            messagebox.showerror("Ошибка ввода", "Текст цитаты не может быть пустым.")
            return
        if not author:
            messagebox.showerror("Ошибка ввода", "Автор не может быть пустым.")
            return
        if not topic:
            messagebox.showerror("Ошибка ввода", "Тема не может быть пустой.")
            return

        new_q = {"text": text, "author": author, "topic": topic}
        self.quotes.append(new_q)

        # Очистить поля
        self.entry_text.delete("1.0", "end")
        self.entry_author.delete(0, "end")
        self.entry_topic.delete(0, "end")

        # Обновить фильтры
        self.update_filter_options()
        messagebox.showinfo("Успех", "Цитата добавлена.")

    def refresh_history_list(self):
        # Применить фильтры
        author_filter = self.author_var.get()
        topic_filter = self.topic_var.get()

        def matches(entry):
            if author_filter and author_filter != "Все":
                if entry.get("author") != author_filter:
                    return False
            if topic_filter and topic_filter != "Все":
                if entry.get("topic") != topic_filter:
                    return False
            return True

        self.history_listbox.delete(0, "end")
        for i, entry in enumerate(self.history):
            if matches(entry):
                display = f"{entry.get('time','')}: "{entry['text']}" — {entry['author']} ({entry['topic']})"
                self.history_listbox.insert("end", display)

    def on_history_double_click(self, event):
            sel = self.history_listbox.curselection()
        if not sel:
            return
        idx = sel[0]
        # Нужно найти idx-ю показанную запись в фильтрованном списке
        author_filter = self.author_var.get()
        topic_filter = self.topic_var.get()

        filtered = []
        for entry in self.history:
            if author_filter and author_filter != "Все" and entry.get("author") != author_filter:
                continue
            if topic_filter and topic_filter != "Все" and entry.get("topic") != topic_filter:
                continue
            filtered.append(entry)

        if idx < len(filtered):
            entry = filtered[idx]
            messagebox.showinfo("Детали цитаты", f"Текст:\n{entry['text']}\n\nАвтор: {entry['author']}\nТема: {entry['topic']}\nВремя: {entry.get('time','')}")
        else:
            return

    def reset_filters(self):
        self.author_var.set("Все")
        self.topic_var.set("Все")
        self.refresh_history_list()

    def update_filter_options(self):
        authors = sorted({q['author'] for q in self.quotes} | {h['author'] for h in self.history})
        topics = sorted({q['topic'] for q in self.quotes} | {h['topic'] for h in self.history})
        authors = ["Все"] + authors
        topics = ["Все"] + topics
        self.author_combo['values'] = authors
        self.topic_combo['values'] = topics
        # если не установлены — ставим "Все"
        if not self.author_var.get():
            self.author_var.set("Все")
        if not self.topic_var.get():
            self.topic_var.set("Все")

    def load_history(self):
        if not os.path.exists(HISTORY_FILE):
            return []
        try:
            with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                data = json.load(f)
                if isinstance(data, list):
                    return data
        except Exception as e:
            messagebox.showwarning("Ошибка", f"Не удалось загрузить историю: {e}")
        return []

    def save_history(self):
        try:
            with open(HISTORY_FILE, "w", encoding="utf-8") as f:
                json.dump(self.history, f, ensure_ascii=False, indent=2)
            messagebox.showinfo("Сохранено", f"История сохранена в {HISTORY_FILE}")
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось сохранить историю: {e}")

    def on_closing(self):
        # Сохраняем без диалога
        try:
            with open(HISTORY_FILE, "w", encoding="utf-8") as f:
                json.dump(self.history, f, ensure_ascii=False, indent=2)
        except Exception:
            pass
        self.root.destroy()

if __name__ == "__main__":
    root = tk.Tk()
    app = QuoteApp(root)
    root.mainloop()
