Welcome to the JSPatch wiki!

## ／／网络
    NSURLSession *session = [NSURLSession sharedSession];
    NSURL *url = [NSURL URLWithString:@"http://ios.mine.com/demo.js"];
    // 通过URL初始化task,在block内部可以直接对返回的数据进行处理
    NSURLSessionTask *task = [session dataTaskWithURL:url
                                    completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
                                        NSString *script = [[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding];
                                        [JPEngine evaluateScript:script];
                                        NSLog(@"4151413131");
                                    }];
    
    // 启动任务
    [task resume];
