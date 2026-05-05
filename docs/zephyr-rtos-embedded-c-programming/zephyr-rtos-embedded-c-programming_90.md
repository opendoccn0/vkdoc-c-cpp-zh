# 发送数据
print ('sending "%s"' % message)
sent = sock.sendto(message, server_address)
