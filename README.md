# Calculator-but-better-
Man it takes too much time as a begginer
from tkinter import *
display=Tk()
display.geometry('693x1390')
display.title('                                               Calculator')
more_visible = False
display.config(bg='lightgray')
Window = Label(display,text="",font=('Arial Bold',20),anchor="w",width=100,bg= 'light cyan' )
Window.place(x=100,y=300,width=500,height=100)
def new_num(num):
    new = Window["text"]
    Window.config(text= new + num)
btn_1 = Button(display,text='1',padx=45,pady=28,command = lambda :
    new_num('1'))
btn_1.place(x=160,y=860)
btn_2 = Button(display,text='2',padx=45,pady=28,command = lambda :
    new_num('2'))
btn_2.place(x=160,y=980)
btn_3 = Button(display,text='3',padx=45,pady=28,command = lambda :
    new_num('3'))
btn_3.place(x=160,y=1100)
btn_4 = Button(display,text='4',padx=45,pady=28,command = lambda :
    new_num('4'))
btn_4.place(x=290,y=860)
btn_5 = Button(display,text='5',padx=45,pady=28,command = lambda :
    new_num('5'))
btn_5.place(x=290,y=980)
btn_6 = Button(display,text='6',padx=45,pady=28,command = lambda :
    new_num('6'))
btn_6.place(x=290,y=1100)
btn_7 = Button(display,text='7',padx=45,pady=28,command = lambda :
    new_num('7'))
btn_7.place(x=420,y=860)
btn_8 = Button(display,text='8',padx=45,pady=28,command = lambda :
    new_num('8'))
btn_8.place(x=420,y=980)
btn_9 = Button(display,text='9',padx=45,pady=28,command = lambda :
    new_num('9'))
btn_9.place(x=420,y=1100)
btn_0 = Button(display,text='0',padx=45,pady=28,command= lambda :
    new_num('0'))
btn_0.place(x=290,y=1220)
def clear():
    Window.config(text="")
btn_AC = Button(display,text="AC",padx=33,pady=28,command=clear)
btn_AC.place(x=160,y=1220)
def sig(sign):
    global no_1,current_sign
    no_1 = Window["text"]
    current_sign = sign
    Window.config(text=(no_1+current_sign))
def Equal():
    global no_1,sig
    equation = Window["text"]
    no_2 = equation[len(no_1)+1:]
    try:
        if current_sign == "+":
            Answer = float(no_1)+float(no_2)
            Window.config(text=str(Answer))
        elif current_sign == "-":
            Answer = float(no_1)-float(no_2)
            Window.config(text=str(Answer))
        elif current_sign == "×":
            Answer = float(no_1)*float(no_2)
            Window.config(text=str(Answer))
        elif current_sign == "^":
            Answer = float(no_1)**float(no_2)
            Window.config(text=str(Answer))
    except:
            Window.config(text="error")
btn_add = Button(display,text="+",padx=41,pady=28,command=lambda:
    sig("+"))
btn_add.place(x=550,y=860)
btn_equal = Button(display,text="=",padx=42,pady=28,command=Equal)
btn_equal.place(x=550,y=1220)
btn_Subtract = Button(display,text="-",padx=45,pady=28,command=lambda:
    sig("-"))
btn_Subtract.place(x=550,y=980)
btn_Multiply = Button(display,text="×",padx=42,pady=28,command=lambda:
    sig("×"))
btn_Multiply.place(x=550,y=1100)
def backspace():
    Space = Window["text"]
    Window.config(text = Space[ :-1 ])
btn_backspace = Button(display,text="⌫",padx=37,pady=28,command=lambda:
    backspace())
def factorial():
    no_1 = int(Window["text"])
    Answer = 1
    for i in range (1,no_1):
        Answer *= i
    Window.config(text=str(Answer))
def squarroot():
    root = Window["text"]
    Answer = float(root)**0.5
    Window.config(text=str(Answer))
def more_buttons():
    global more_visible,btn_Power,btn_underroot,btn_factorial
    if not more_visible:
        btn_Power = Button(display,text="^",padx=45,pady=28,command=lambda:
            sig("^"))
        btn_Power.place(x=40,y=980)
        btn_underroot = Button(display,text="√",padx=45,pady=28,command=lambda:
            squarroot())
        btn_underroot.place(x=40,y=1100)
        btn_factorial = Button(display,text="!",padx=45,pady=28,command=lambda:
            factorial())
        btn_factorial.place(x=40,y=1220)
        more_visible = True
    else:
        btn_Power.place_forget()
        btn_underroot.place_forget()
        btn_factorial.place_forget()
        more_visible = False
btn_backspace.place(x=420,y=1220)
btn_more = Button(display,text="⎋",padx=40,pady=28,command=lambda:
    more_buttons())
btn_more.place(x=40,y=860)
display.mainloop()