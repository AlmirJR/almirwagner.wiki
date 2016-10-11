from tkinter import *<br>
box = Button(text="Ok", command='exit')<br>
box.pack()<br>
box.mainloop()<br>
===================================================<br>
from tkinter import *  # Python 3<br>
<br>
class App:<br>
<br>
    def __init__(self, master):<br>
        frame = Frame(master)<br>
        frame.pack()<br>
<br>
        self.button = Button(frame, text="QUIT", fg="red", command=master.destroy)<br>
        self.button.pack(side=LEFT)<br>
<br>
        self.hi_there = Button(frame, text="Oi!", command=self.say_hi)<br>
        self.hi_there.pack(side=LEFT)<br>
<br>
    def say_hi(self):<br>
        print("Ola' mundo!")<br>
<br>
root = Tk()<br>
app = App(root)<br>
root.mainloop()<br>
