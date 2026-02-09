# rip-Mak
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class WebController {

    @GetMapping("/hello")
    public String sayHello(Model model) {
        model.addAttribute("message", "ยินดีต้อนรับสู่เว็บไซต์ที่สร้างด้วย Java!");
        return "index"; // จะไปเรียกไฟล์ index.html
    }
}

















