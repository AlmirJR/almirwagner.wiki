import smtplib

smtp = smtplib.SMTP('smtp.gmail.com', 587)<br>
smtp.starttls()<br>
<br>
smtp.login('seuemail@gmail.com', 'suasenha')<br>
<br>
de = 'seuemail@gmail.com'<br>
para = ['seuemail@gmail.com']<br>
msg = """From: %s<br>
To: %s<br>
Subject: Buteco Open Source<br>
<br>
Email de teste do Buteco Open Source.""" % (de, ', '.join(para))<br>
<br>
smtp.sendmail(de, para, msg)<br>
<br>
smtp.quit()<br>