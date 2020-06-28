## cling opencv2/opencv.hpp

Insert following code at opencv2/opencv.hpp
```
#include<string>
#include<fstream>
#include<iostream>
#include"../xtl/xbase64.hpp"
#include"../xeus/xjson.hpp"
namespace cv{
        void imshow(std::string name,cv::Mat img){
                std::cout << name << std::endl;
                cv::imwrite("/tmp/a.png",img);
                std::ifstream fin("/tmp/a.png",std::ios::binary);
                std::stringstream buffer;
                buffer << fin.rdbuf();
                xeus::xjson mime;
                mime["image/png"]=xtl::base64encode(buffer.str());
                xeus::get_interpreter().display_data(
                    std::move(mime)
                    ,xeus::xjson::object()
                    ,xeus::xjson::object());
                remove("/tmp/a.png");
        }
        cv::Mat imread(const char* url){
                std::ostringstream oss;
                oss <<"curl -L " << url << " -o /tmp/b.png";
                system(oss.str().c_str());
                cv::Mat img=cv::imread("/tmp/b.png",IMREAD_COLOR);
                remove("/tmp/b.png");
                return img;
        }
}
```