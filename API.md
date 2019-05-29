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
```C#
if (Equals("broadcast", str))
{
   state = "broad";
   byte[] sdata = Encoding.UTF8.GetBytes(model);
   udp.Send(sdata, sdata.Length, broad);
   state = "send: " + sdata;
}
```

## TCP connection
When user picked one of the ip user got, PC send selected ip using UDP.
```python
UDPqueue.append(msg)
```
if mobile recieve one's ip, try to connect TCP socket.
```C#
else if (Equals(model, str))
{
state = "model";
   UI.instance.setparam1(-1);
   UI.instance.setparam2(-1);
   UI.instance.setstatus(UI.testStatus.Connect);  
}
```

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
```C#
if (command[0].Equals("data"))
{
   name = command[1];
   size = Convert.ToInt32(command[4]);
   param1 = Convert.ToInt32(command[2]);
   param2 = Convert.ToInt32(command[3]);
   D = new byte[size];
   toggle = true;
   UI.instance.setdatasize(size);
   UI.instance.setparam1(-1);
   UI.instance.setparam2(-1);
   UI.instance.setstatus(UI.testStatus.Loading);
}
```
receiving data
```C#
for (int i = 0; i < n; i++)
{
   D[count] = buff[i];
   count++;
}
UI.instance.setloaded(count);
int pro = count/(size / 100);
UI.instance.setprogress(pro);
```
```C#
else if (command[0].Equals("end"))
{
   toggle = false;
   size = 0;
   count = 0;
   Data = D;
   string[] file = name.Split('.');
   if (file[file.Length - 1].Equals("jpg"))
   {
      UI.instance.setparam1(param1);
      UI.instance.setparam2(param2);
      UI.instance.setstatus(UI.testStatus.Image);
   }
   else if (file[file.Length - 1].Equals("mp4"))
   {
      UI.instance.setparam1(param1);
      UI.instance.setparam2(param2);
      UI.instance.setstatus(UI.testStatus.Video);
   }
   param1 = -1;
   param2 = -1;
   UI.instance.setdatasize(0);
   UI.instance.setloaded(0);
   UI.instance.setprogress(0);
}
```
* [Image](https://github.com/I-EGO/I-EGO/wiki/API#Image)
* [Video](https://github.com/I-EGO/I-EGO/wiki/API#Video)

## Record transmission
when user want to strat recording eeg data, send message 'start'.
when user want to stop recording eeg data, send message 'stop'.
```python
TCPqueue.append('start'.encode())
TCPqueue.append('stop'.encode())
```
mobile excute corresponding api is provided by [Looxid Labs](https://looxidlabs.com/)
```C#
else if (command[0].Equals("start"))
{
   lxvrManager.RecordingStart(model, "1", false, resultSuccessCallback, resultFailCallback);
}
```
```C#
else if (command[0].Equals("stop"))
{
   lxvrManager.RecordingStop(model, "1", resultSuccessCallback, resultFailCallback);
}
```

## Result transmission
when user display result on mobile, send 'result' message and result.
send 'loading' message together, user can puase data playing on mobile.
```python
TCPqueue.append('loading'.encode())
TCPqueue.append(('result ' + str(result)).encode())
```
then mobile display.
```C#
else if (command[0].Equals("loading"))
{
   UI.instance.setparam1(-1);
   UI.instance.setparam2(-1);
   UI.instance.setstatus(UI.testStatus.Loading);
}
```
```C#
else if (command[0].Equals("result"))
{
   UI.instance.setparam1(-1);
   UI.instance.setparam2(-1);
   UI.instance.setstatus(UI.testStatus.Result);
}
```
*[Loading](https://github.com/I-EGO/I-EGO/wiki/API#Loading)
*[Result](https://github.com/I-EGO/I-EGO/wiki/API#Result).

## Mobile UI
mobile application has 8 status
* [init](https://github.com/I-EGO/I-EGO/wiki/API#init)
* [Intro](https://github.com/I-EGO/I-EGO/wiki/API#Intro)
* [Connect](https://github.com/I-EGO/I-EGO/wiki/API#Connect)
* [Image](https://github.com/I-EGO/I-EGO/wiki/API#Image)
* [Video](https://github.com/I-EGO/I-EGO/wiki/API#Video)
* [Loading](https://github.com/I-EGO/I-EGO/wiki/API#Loading)
* [Result](https://github.com/I-EGO/I-EGO/wiki/API#Result)
* [End](https://github.com/I-EGO/I-EGO/wiki/API#End)

### init


### Intro


### Connect


### Image


### Video


### Loading


### Result


### End



# precautions
1. every data appended on TCPqueue, must be string data & encoded.
2. if you want add function on this program, make string protocol & mobile status without duplication.

