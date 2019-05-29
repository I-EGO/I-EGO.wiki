# API
we make some protocol to communicate between PC and mobile.
- [UDP connection](https://github.com/I-EGO/I-EGO/wiki/API#UDP-connection)
- [TCP connection](https://github.com/I-EGO/I-EGO/wiki/API#TCP-connection)
- [Data transmission](https://github.com/I-EGO/I-EGO/wiki/API#Data-transmission)
- [Record transmission](https://github.com/I-EGO/I-EGO/wiki/API#Record-transmission)
- [Result transmission](https://github.com/I-EGO/I-EGO/wiki/API#Result-transmission)
- [mobile UI](https://github.com/I-EGO/I-EGO/wiki/API#mobile-UI)
[precautions](https://github.com/I-EGO/I-EGO/wiki/API#precautions)
## UDP connection
when user click connect button in PC, PC send broadcast message using UDP.
```python
UDPqueue.append('broadcast')
```
if mobile recieve 'broadcast', resend one's ip.

## TCP connection
When user picked one of the ip user got, PC send selected ip using UDP.
```python
UDPqueue.append(msg)
```
if mobile recieve one's ip, try to connect TCP socket.

## Data transmission
if user wnat to send data, load on TCPqueue.
first, send message following format.
 * 'data'
 * filename
 * screen type (stereo, 180˚, 360˚)
 * direction type (none, topdown, leftright)
 * data length
second, send data.
finally, sned 'end' message.
```python
TCPqueue.append(('data ' + line[length-1] + ' ' + str(screentype.get()) + ' '
           + str(dirtype.get()) + ' ' + str(len(data))).encode())
TCPqueue.append(data)
TCPqueue.append('end'.encode())
```
mobile receive message and data.

## Record transmission
when user want to strat recording eeg data, send message 'start'.
when user want to stop recording eeg data, send message 'stop'.
```python
TCPqueue.append('start'.encode())
TCPqueue.append('stop'.encode())
```
mobile excute corresponding api is provided by [Looxid Labs](https://looxidlabs.com/)

## Result transmission
when user display result on mobile, send 'result' message and result.
send 'loading' message together, user can puase data playing on mobile.
```python
TCPqueue.append('loading'.encode())
TCPqueue.append(('result ' + str(result)).encode())
```
then mobile display result.

## Mobile UI


# precautions
1. every data appended on TCPqueue, must be string data & encoded.
2. if you want add function on this program, make string protocol without duplication.

