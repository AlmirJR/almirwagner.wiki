from wx import *<br>
<br>
ID_ABOUT = 101<br>
ID_EXIT  = 102<br>
<br>
class MyFrame(wx.Frame):<br>
&emsp;    def __init__(self, parent, ID, title):<br>
&emsp;  &emsp;      wx.Frame.__init__(self, parent, ID, title,<br>
&emsp;&emsp;                         wx.DefaultPosition, wx.Size(200, 150))<br>
&emsp;        self.CreateStatusBar()<br>
&emsp;        self.SetStatusText("This is the statusbar")<br>
&emsp;        menu = wx.Menu()<br>
&emsp;        menu.Append(ID_ABOUT, "&About", "More information about this program")<br>
&emsp;        menu.AppendSeparator()<br>
&emsp;        menu.Append(ID_EXIT, "E&xit", "Terminate the program")<br>
&emsp;        menuBar = wx.MenuBar()<br>
&emsp;        menuBar.Append(menu, "&File");<br>
&emsp;        self.SetMenuBar(menuBar)<br>
<br>
class MyApp(wx.App):<br>
    def OnInit(self):<br>
        frame = MyFrame(None, -1, "Hello from wx.Python")<br>
        frame.Show(True)<br>
        self.SetTopWindow(frame)<br>
        return True<br>
<br>
app = MyApp(0)<br>
app.MainLoop()<br>