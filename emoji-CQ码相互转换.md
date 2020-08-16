😂：U+1F602 -> [CQ:emoji,id=128514]<br>
Emoji本质一个Unicode码，UTF-16下这个符号表示为/u1f602
### Emoji转换CQ码
CQ码的这个id就是将这个Unicode码的CodePoint(/u后面的16进制数字)转换为10进制<br>
C#代码示例：
```CSharp
foreach (var a in result)
{
    //UTF-8下，大部分的emoji都是以\ud83d开头
    if (a == '\ud83d' && result.IndexOf(a) != result.Length - 1)
    {
        //取这个emoji
        string str = a.ToString() + result[result.IndexOf(a) + 1].ToString();
        UTF32Encoding enc = new UTF32Encoding(true, false);
        byte[] bytes = enc.GetBytes(str);//转换字节数组
        //使用BitConvert将字节数组转换为16进制，之后转换为10进制即可
        result = result.Replace(str, CQApi.CQCode_Emoji(Convert.ToInt32(BitConverter.ToString(bytes).Replace("-", ""), 16)).ToString());
        break;
    }
}
//之后的这个result就是转换之后的结果了
```
### CQ码转换Emoji
```CSharp
//item是CQ码
int src = Convert.ToInt32(item.Items["id"]);
text = text.Replace(item.ToSendString(), Encoding.UTF32.GetString(BitConverter.GetBytes(src)));
```