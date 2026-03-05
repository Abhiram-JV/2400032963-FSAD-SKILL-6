SKILL 6 – Spring MVC Web Request Handling
Repo

skill6-spring-mvc-demo

HomeController.java
package com.demo.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class HomeController {

    @RequestMapping("/home")
    public String home(){
        return "home";
    }

}
