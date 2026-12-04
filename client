import threading
from socket import *
from customtkinter import *


class MainWindow(CTk):

    def __init__(self):
        super().__init__()

        self.geometry("750x500")
        self.minsize(450, 350)
        self.title("🐈‍⬛ Shadow Cat")
        self.configure(fg_color="#11141C")

        # Кольори
        self.bg = "#11141C"
        self.panel = "#191D27"
        self.panel2 = "#252A36"
        self.accent = "#7657FF"
        self.hover = "#6040D9"
        self.text_color = "#E1E5F0"

        self.username = "Artem"

        self.sock = None
        self.connected = False

        self.is_show_menu = False
        self.menu_width = 30
        self.menu_speed = 10

        # =========================
        # МЕНЮ
        # =========================

        self.menu_frame = CTkFrame(
            self,
            width=30,
            fg_color=self.panel,
            corner_radius=0
        )

        self.menu_frame.place(x=0, y=0)
        self.menu_frame.pack_propagate(False)

        self.btn = CTkButton(
            self,
            text="▶",
            width=30,
            height=35,
            fg_color=self.accent,
            hover_color=self.hover,
            command=self.toggle_show_menu
        )

        self.btn.place(x=0, y=0)

        # =========================
        # ЗАГОЛОВОК
        # =========================

        self.header = CTkFrame(
            self,
            height=55,
            fg_color=self.panel2,
            corner_radius=0
        )

        self.header.pack_propagate(False)

        self.header_label = CTkLabel(
            self.header,
            text="🐈‍⬛ SHADOW CAT",
            font=("Arial", 20, "bold"),
            text_color="#A78BFA"
        )

        self.header_label.pack(pady=12)

        # =========================
        # ЧАТ
        # =========================

        self.chat_field = CTkTextbox(
            self,
            font=("Arial", 14),
            fg_color=self.bg,
            text_color=self.text_color,
            corner_radius=10,
            border_width=0,
            wrap="word"
        )

        self.chat_field.configure(state="disabled")

        # =========================
        # ПОЛЕ ВВЕДЕННЯ
        # =========================

        self.message_entry = CTkEntry(
            self,
            placeholder_text="Введіть повідомлення...",
            height=40,
            fg_color=self.panel,
            text_color="white",
            border_color=self.accent,
            font=("Arial", 13)
        )

        self.message_entry.bind(
            "<Return>",
            lambda event: self.send_message()
        )

        # =========================
        # КНОПКА ВІДПРАВКИ
        # =========================

        self.send_button = CTkButton(
            self,
            text="➤",
            width=50,
            height=40,
            fg_color=self.accent,
            hover_color=self.hover,
            font=("Arial", 18, "bold"),
            command=self.send_message
        )

        # =========================
        # ПІДКЛЮЧЕННЯ ДО СЕРВЕРА
        # =========================

        try:
            self.sock = socket(AF_INET, SOCK_STREAM)

            self.sock.connect(("localhost", 8080))

            self.connected = True

            self.add_message("🐾 Ви приєдналися до Shadow Cat!")

            threading.Thread(
                target=self.recv_message,
                daemon=True
            ).start()

        except Exception as e:
            self.add_message(f"❌ Помилка підключення: {e}")

        # Закриття вікна
        self.protocol("WM_DELETE_WINDOW", self.close_app)

        self.adaptive_ui()

    # =========================
    # ВІДКРИТТЯ МЕНЮ
    # =========================

    def toggle_show_menu(self):

        self.is_show_menu = not self.is_show_menu

        if self.is_show_menu:

            self.btn.configure(text="◀")

            self.label = CTkLabel(
                self.menu_frame,
                text="🐈‍⬛ ПРОФІЛЬ",
                font=("Arial", 16, "bold"),
                text_color="#A78BFA"
            )

            self.label.pack(pady=(60, 15))

            self.entry = CTkEntry(
                self.menu_frame,
                placeholder_text="Ваше ім'я",
                width=160
            )

            self.entry.insert(0, self.username)
            self.entry.pack(pady=5)

            self.save_button = CTkButton(
                self.menu_frame,
                text="Зберегти",
                width=150,
                fg_color=self.accent,
                hover_color=self.hover,
                command=self.change_username
            )

            self.save_button.pack(pady=10)

            self.menu_info = CTkLabel(
                self.menu_frame,
                text="🐾 Загальний чат",
                text_color=self.text_color,
                font=("Arial", 13)
            )

            self.menu_info.pack(pady=20)

        else:

            self.btn.configure(text="▶")

            self.label.destroy()
            self.entry.destroy()
            self.save_button.destroy()
            self.menu_info.destroy()

        self.show_menu()

    # =========================
    # ЗМІНА ІМЕНІ
    # =========================

    def change_username(self):

        name = self.entry.get().strip()

        if name:
            self.username = name
            self.add_message(
                f"🐈 Ваше нове ім'я: {name}"
            )

    # =========================
    # АНІМАЦІЯ МЕНЮ
    # =========================

    def show_menu(self):

        width = self.menu_frame.winfo_width()

        if self.is_show_menu and width < 200:

            self.menu_frame.configure(
                width=min(width + self.menu_speed, 200)
            )

            self.after(10, self.show_menu)

        elif not self.is_show_menu and width > 30:

            self.menu_frame.configure(
                width=max(width - self.menu_speed, 30)
            )

            self.after(10, self.show_menu)

    # =========================
    # АДАПТИВНИЙ ІНТЕРФЕЙС
    # =========================

    def adaptive_ui(self):

        if not self.winfo_exists():
            return

        window_width = self.winfo_width()
        window_height = self.winfo_height()

        menu_width = self.menu_frame.winfo_width()

        self.menu_frame.configure(
            height=window_height
        )

        self.btn.place(x=0, y=0)

        # Заголовок
        self.header.place(
            x=menu_width,
            y=0,
            width=window_width - menu_width,
            height=55
        )

        # Чат
        self.chat_field.place(
            x=menu_width,
            y=55,
            width=window_width - menu_width,
            height=window_height - 110
        )

        # Поле введення
        self.message_entry.place(
            x=menu_width + 10,
            y=window_height - 48,
            width=max(50, window_width - menu_width - 80)
        )

        # Кнопка
        self.send_button.place(
            x=window_width - 60,
            y=window_height - 48
        )

        self.after(50, self.adaptive_ui)

    # =========================
    # ДОДАВАННЯ ПОВІДОМЛЕННЯ
    # =========================

    def add_message(self, text):

        if not self.winfo_exists():
            return

        self.chat_field.configure(state="normal")

        self.chat_field.insert(
            "end",
            text + "\n\n"
        )

        self.chat_field.see("end")

        self.chat_field.configure(state="disabled")

    # =========================
    # ВІДПРАВКА ПОВІДОМЛЕНЬ
    # =========================

    def send_message(self):

        message = self.message_entry.get().strip()

        if not message:
            return

        if not self.connected:
            self.add_message("❌ Немає з'єднання із сервером!")
            return

        data = f"{self.username}@{message}\n"

        try:
            self.sock.sendall(
                data.encode("utf-8")
            )

            self.add_message(
                f"🐈‍⬛ Ви: {message}"
            )

            self.message_entry.delete(0, "end")

        except OSError:
            self.add_message("❌ Не вдалося надіслати повідомлення!")

    # =========================
    # ОТРИМАННЯ ПОВІДОМЛЕНЬ
    # =========================

    def recv_message(self):

        buffer = ""

        while self.connected:

            try:
                data = self.sock.recv(4096)

                if not data:
                    break

                buffer += data.decode("utf-8")

                while "\n" in buffer:

                    message, buffer = buffer.split("\n", 1)

                    if message.strip():

                        self.after(
                            0,
                            self.add_message,
                            "🐾 " + message
                        )

            except OSError:
                break

        self.connected = False

        try:
            self.after(
                0,
                self.add_message,
                "❌ З'єднання із сервером втрачено!"
            )
        except Exception:
            pass

    # =========================
    # ЗАКРИТТЯ ПРОГРАМИ
    # =========================

    def close_app(self):

        self.connected = False

        if self.sock:

            try:
                self.sock.shutdown(SHUT_RDWR)
            except OSError:
                pass

            try:
                self.sock.close()
            except OSError:
                pass

        self.destroy()


win = MainWindow()
win.mainloop()
