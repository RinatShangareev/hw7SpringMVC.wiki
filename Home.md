@Entity
@Table(name = "results")
public class Result {
    @Id
    @Column(name = "id", unique = true, nullable = false, length = 36)
    private String id= UUID.randomUUID().toString();

    @CreationTimestamp
    @Column(name = "dt_create") 
    private LocalDateTime dtCreate; 
	
    @Column(name = "user_ip", nullable = false)
    private String userIp;
    
    @Column(name ="question_num", nullable = false)
    private String questionNum;
    
    @Column(name ="answer_num")
    private String answerNum;   
    
    @Column(name ="comment", length = 1000)
    private String comment;   

	@Column(name ="description", length = 1000)
    private String description;
	
	@Transient
	private int questionNumInt;
			
	public int getQuestionNumInt() {
		return Integer.parseInt(questionNum);
	}

	@Transient
	private String dtCreateView;
	
//	@Transient
//	private String answerName;
//	
//	public String getAnswerName() {
//		
//		int qNum = questionNumInt;
//		
//		if (qNum ==  1) {	
//		    switch (Integer.parseInt(answerNum)){
//			  case 1: return "Менее 2-ух месяцев";
//			  case 2: return "От 2 до 6 месяцев";
//			  case 3: return "От 7 месяцев до 3-х лет";
//			  case 4: return "От 3-х до 10 лет";				
//		  }
//		}
//				
//		if (qNum ==  2) {		
//			switch (Integer.parseInt(answerNum)){
//			  case 1: return "В первый день";
//			  case 2: return "В течение 3 дней";
//			  case 3: return "В течение 7 дней";
//			  case 4: return "Более 10 дней";
//		  }
//		}
//		
//		if (qNum ==  3 || qNum == 4 || qNum ==  5) {		
//			switch (Integer.parseInt(answerNum)){
//			  case 1: return "4";
//			  case 2: return "3";
//			  case 3: return "2";
//			  case 4: return "1";
//		  }
//		}
//		
//		if (qNum ==  6) {		
//			switch (Integer.parseInt(answerNum)){
//			  case 1: return "Да";
//			  case 2: return "Нет";
//		  }
//		}
//		
//		if (qNum ==  8) {		
//			switch (Integer.parseInt(answerNum)){
//			  case 1: return "Скорость решения обращений";
//			  case 2: return "Качество выполнения обращений";
//			  case 3: return "Информирование о сбоях, регламентных работах";
//			  case 4: return "Простота и удобство оформления обращений";
//			  case 5: return "Вежливость сотрудников";
//			  case 6: return "Другое";			  
//		  }
//		}
//		
//		if (qNum ==  9 || qNum ==  10) {		
//			switch (Integer.parseInt(answerNum)){
//			  case 1: return "Сервис Деск";
//			  case 2: return "БОСС-Референт";
//			  case 3: return "ЦФТ";
//			  case 4: return "Рабочее место";
//			  case 5: return "Электронная почта";
//			  case 6: return "Доступ в Интернет";	
//			  case 7: return "Телефония на рабочем месте";	
//			  case 8: return "Файловые ресурсы";	
//			  case 9: return "Банкоматы";	
//			  case 10: return "Баланс Платформа";	
//			  case 11: return "Другой";	
//		  }
//		}
//       
//		return "";
//	}

	@Transient
	private String questionName;	  
		
	public String getQuestionName() {
		switch (Integer.parseInt(questionNum)) {
		case 1:			
			return "Как долго Вы работаете в компании «РГС Банк»?";
		case 2:			
			return "В течение какого срока вы получили полностью готовое рабочее место (ПК с установленным программным обеспечением и доступами)?";
		case 3:			
			return "Оцените дружелюбие и готовность ИТ специалистов помочь?";
		case 4:			
			return "Оцените скорость выполнения обращений?";
		case 5:			
			return "Оцените качество выполнения обращений?";
		case 6:			
			return "Устраивают ли Вас способы подачи обращений?";
		case 7:			
			return "Расскажите, что Вас устраивает/не устраивает в способах подачи обращений?";
		case 8:			
			return "Что в первую очередь должно быть улучшено в работе ИТ поддержки (не более 2)?";
		case 9:			
			return "Выберите ИТ сервис, который по вашему мнению самый наилучший (не менее 3)";
		case 10:			
			return "Выберите ИТ сервис, который по вашему мнению самый наихудший (не менее 3)";
		case 11:			
			return "Поделитесь самым позитивным опытом взаимодействия с ИТ.";
		case 12:			
			return "Поделитесь самым негативным опытом взаимодействия с ИТ.";
		case 13:			
			return "Посоветуйте, что можно улучшить.";
		default:
			return "";
		}
	}

	public String getDtCreateView() {
		 DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy HH:mm:ss");
		 if (dtCreate != null && dtCreate != LocalDateTime.MIN) {
		     String formattedDateTime = dtCreate.format(formatter);		
	    	 return formattedDateTime;
		 } else {
			    return "";
		 }
	}

	public Result(String id, LocalDateTime dtCreate, String userIp, String questionNum, String answerNum,
			String comment, String description) {
		super();
		this.id = id;
		this.dtCreate = dtCreate;
		this.userIp = userIp;
		this.questionNum = questionNum;
		this.answerNum = answerNum;
		this.comment = comment;
		this.description = description;
	}