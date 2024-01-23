## BufferedReader란
- 버퍼를 사용하여 읽기를 하는 함수   
- BufferedReader는 enter로만 구분한다. 
- 버퍼공간에 저장해 두었다가 한 번에 내보내서 빠르다.

<br>

## 버퍼를 사용하지 않는 입력 vs 버퍼를 사용하는 입력
- 버퍼를 사용하지 않는 입력 : 키보드의 입력이 키를 누르는 즉시 바로 프로그램에 전달한다
- 버퍼를 사용하는 입력 : 키보드의 입력이 있을 때마다 한 문자씩 버퍼로 전송한다. 버퍼가 가득 차거나  개행문자가 나타나면 버퍼의 내용을 한 번에 프로그램에 전달한다

<br>

## `BufferedReader.readline()`
Reads a line of text.    
A line is considered to be terminated by any one of a line feed ('\n'), a carriage return ('\r'), or a carriage return followed immediately by a linefeed.

<br>

## `BufferedReader.read(char[] cbuf, int off, int len)`
Reads a single character.   
Read data and stores it in the given character array cbuf.

<br>

## 💡 웹 서버 구현에 적용하기
- HTTP Request에서 request line과 header는 CRLF로 구분되어 있어서 `readline`을 쓴다.
- 반면 request body는 CRLF로 구분되어 있지 않아 readline으로 읽을 수 없고 `read`를 써야한다.