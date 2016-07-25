func textViewDidChange(textView: UITextView) {
        
        // 限制输入文本长度===常常由于联想输入的缘故，会有很多字符一起输入
        
        print(textView.markedTextRange)
        
        if (textView.text.characters.count > 10 && textView.markedTextRange == nil) {
            
            
            let alert = UIAlertView(title: "提示", message: "字数不能超过10个", delegate: nil, cancelButtonTitle: "确定")
            
            
            alert.show()
            
            
            textView.text = (textView.text as NSString).substringToIndex(10)
            
            
        }
        
        
    }
