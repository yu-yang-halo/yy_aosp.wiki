LIBS += -lDbgHelp

#include <DbgHelp.h>

#include <Windows.h>

#include <QMessageBox>

LONG ApplicationCrashHandler(EXCEPTION_POINTERS *pException){//程式异常捕获
        /*
          ***保存数据代码***
        */
        //创建 Dump 文件
        HANDLE hDumpFile = CreateFileA("thcolorsort_error.dmp", GENERIC_WRITE, 0, NULL, CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
        if( hDumpFile != INVALID_HANDLE_VALUE){
            //Dump信息
            MINIDUMP_EXCEPTION_INFORMATION dumpInfo;
            dumpInfo.ExceptionPointers = pException;
            dumpInfo.ThreadId = GetCurrentThreadId();
            dumpInfo.ClientPointers = TRUE;
            //写入Dump文件内容
            MiniDumpWriteDump(GetCurrentProcess(), GetCurrentProcessId(), hDumpFile, MiniDumpNormal, &dumpInfo, NULL, NULL);
        }
        //这里弹出一个错误对话框并退出程序
        EXCEPTION_RECORD* record = pException->ExceptionRecord;
        QString errCode(QString::number(record->ExceptionCode,16)),errAdr(QString::number((uint)record->ExceptionAddress,16)),errMod;
        QMessageBox::critical(NULL,"程式崩溃","<FONT size=4><div><b>对于发生的错误，表示诚挚的歉意</b><br/></div>"+
            QString("<div>错误代码：%1</div><div>错误地址：%2</div></FONT>").arg(errCode).arg(errAdr),
            QMessageBox::Ok);
        return EXCEPTION_EXECUTE_HANDLER;
}



  SetUnhandledExceptionFilter((LPTOP_LEVEL_EXCEPTION_FILTER)ApplicationCrashHandler);//注冊异常捕获函数

windbg调试dump：
SRV*C:\symbols*http://msdl.microsoft.com/download/symbols

!analyze -v