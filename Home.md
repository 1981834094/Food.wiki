#initial.py
import tkinter as tk
import manager
import student
import teacher
def frame():
    global root
    root = tk.Tk()
    root.title('校园美味共享平台')
    root.geometry("1000x600+1000+600")  # 长x宽+x*y                            
    btn1 = tk.Button(root)# 按钮1
    btn1["text"] = "管理员"
    btn1["command"]=exit_manager
    btn1["font"]=('微软雅黑',15)
    btn1.place(relx=0.1, x=20, y=460, relwidth=0.2, relheight=0.1)        
    btn2 = tk.Button(root)# 按钮2
    btn2["text"] = "学生"
    btn2["command"]=exit_student
    btn2["font"]=('微软雅黑',15)
    btn2.place(relx=0.1, x=300, y=460, relwidth=0.2, relheight=0.1)            
    btn3 = tk.Button(root)# 按钮3
    btn3["text"] = "教职工"
    btn3["command"]=exit_teacher
    btn3["font"]=('微软雅黑',15)
    btn3.place(relx=0.1, x=580, y=460, relwidth=0.2, relheight=0.1)         
    Label0 = tk.Label(root, text="请选择你的用户类型")
    Label0["font"]=('微软雅黑',18)
    Label0.place(x=380,y=400)        
    Label1 = tk.Label(root, text="欢迎来到校园美味共享系统")
    Label1["font"]=('微软雅黑',25)
    Label1.place(x=300,y=40)   
    canvas = tk.Canvas(root, height=250, width=500) # 中 
    image_file = tk.PhotoImage(file='2.gif')
    image = canvas.create_image(250, 100, image=image_file) 
    canvas.place(x=250, y=120)
    root.mainloop()

def exit_manager():
    root.destroy() 
    manager.frame()
    
def exit_student():
    root.destroy() 
    student.frame()
    
def exit_teacher():
    root.destroy() 
    teacher.frame()
        
if __name__ == '__main__':
frame()