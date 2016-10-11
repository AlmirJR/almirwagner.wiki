from wx import *<br>
<br>
ID_ABOUT = 101<br>
ID_EXIT  = 102<br>
<br>
class MyFrame(wx.Frame):<br>
    def __init__(self, parent, ID, title):<br>
        wx.Frame.__init__(self, parent, ID, title,<br>
                         wx.DefaultPosition, wx.Size(200, 150))<br>
        self.CreateStatusBar()<br>
        self.SetStatusText("This is the statusbar")<br>
        menu = wx.Menu()<br>
        menu.Append(ID_ABOUT, "&About", "More information about this program")<br>
        menu.AppendSeparator()<br>
        menu.Append(ID_EXIT, "E&xit", "Terminate the program")<br>
        menuBar = wx.MenuBar()<br>
        menuBar.Append(menu, "&File");<br>
        self.SetMenuBar(menuBar)<br>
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