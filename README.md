// Абстрактний декоратор
abstract class MessageDecorator implements Message {
    protected Message wrapper;

    public MessageDecorator(Message message) {
        this.wrapper = message;
    }

    @Override
    public String getContent() {
        return wrapper.getContent();
    }
}

// 1. Декоратор для шифрування (Base64 для прикладу)
class EncryptionDecorator extends MessageDecorator {
    public EncryptionDecorator(Message message) {
        super(message);
    }

    @Override
    public String getContent() {
        return Base64.getEncoder().encodeToString(super.getContent().getBytes());
    }
}

// 2. Декоратор для стиснення (видалення зайвих пробілів)
class CompressionDecorator extends MessageDecorator {
    public CompressionDecorator(Message message) {
        super(message);
    }

    @Override
    public String getContent() {
        return super.getContent().trim().replaceAll("\\s+", " ");
    }
}

// 3. Декоратор для додавання дати та часу
class TimestampDecorator extends MessageDecorator {
    public TimestampDecorator(Message message) {
        super(message);
    }

  @Override
    public String getContent() {
        DateTimeFormatter dtf = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss");
        return "[" + dtf.format(LocalDateTime.now()) + "] " + super.getContent();
    }
}

// 4. Декоратор для додавання ПІБ автора
class AuthorDecorator extends MessageDecorator {
    private String authorName = "Олександр Петренко"; // Прізвище та ім'я

  public AuthorDecorator(Message message) {
        super(message);
    }
              
  @Override
    public String getContent() {
        return super.getContent() + " (Автор: " + authorName + ")";
    }
}
