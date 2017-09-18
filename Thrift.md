# Thrift

## Server
	public static void startServer() {  

		new Thread(new Runnable() {  
			public void run() {  
				try {  
					TServer server = createTServer();  
					server.serve();  
				} catch (Exception e) {  
					e.printStackTrace();   
				}  
			}  
		}).start();  
	}  

	private static TServer createTServer() throws TTransportException {  

		int port = 18889;    
		TMultiplexedProcessor processor = new TMultiplexedProcessor();  
		TServerTransport transport = new TServerSocket(port);  
		processor.registerProcessor("DBRecoverService",  
				new DBRecoverService.Processor<DBRecoverServiceImpl>(new DBRecoverServiceImpl()));  
		TServer server = new TThreadPoolServer(new TThreadPoolServer.Args(transport).processor(processor));  
		return server;  
	}  
}  


### Service  
public class DBRecoverServiceImpl implements DBRecoverService.Iface {  

	@Override  
	public String recoverFlag(String flag) throws TException {  
		//恢复数据库(备恢复到主)  
		boolean b = DBRecover.newInstance().Recover();  
		if (b) {  
			return "1"; // 0:失败 1：成功  
		}  
		return "0";  
	}  

}  

public class DBRecoverService {...}  


### client  
public class DBRecoveryClient {  
	static Logger logger = Logger.getLogger(DBRecoveryClient.class);  
	private static String flag = "begin";  

	public static String recoveryADB() {  

		TSocket transport = new TSocket(GlobalData.ip_for_manager, GlobalData.managerDBRecoveryThriftPort);  
		TBinaryProtocol protocol = new TBinaryProtocol(transport);  
		TMultiplexedProtocol recover = new TMultiplexedProtocol(protocol, "DBRecoverService");  
		DBRecoverService.Client client = new DBRecoverService.Client(recover);  
		String result = "";  
		try {  
			transport.open();  
			result = client.recoverFlag(flag);  
		} catch (Exception e) {  
			e.printStackTrace();  
		} finally {  
		  if (transport.isOpen()) {  
		      transport.close();  
		      transport = null;  
          }  
        }  
        return result;  
	}  
}  

public class DBRecoverService {...}  