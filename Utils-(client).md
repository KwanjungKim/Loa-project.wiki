## fetchUtils

### aims at...

1. **axios instance 정의**  
매 axios 호출에 대한 default API url 경로와 공통 headers, timeout 등을 정의한다.  
2. **axios interceptors 정의**  
매 request, response의 반환 값에 대한 .then, .catch 문을 실행하기 이전에 request configurations 및 response 객체를 핸들링하는 로직을 작성한다.  
3. **모든 API 호출에 대하여 적용하고자 하는 response 결과값의 타입을 정의하고 관련한 데이터 및 에러 핸들링 로직을 작성**  
API 호출의 결과 값을 프론트에서 한 번 더 통일함으로써 예측 가능/불가능한 에러를 방지하고 API 호출 로직을 간소화하고자 한다.

### code

```javascript
import axios, { AxiosResponse } from "axios";

const baseURL = import.meta.env.VITE_APP_API_URL || "http://localhost:8080";

// axios instance 정의
const Axios = axios.create({
  baseURL,
  headers: {
    "Content-type": "application/json",
    "Access-Control-Allow-Origin": "*",
  },
  timeout: 5000,
});

// axios instance의 request, response에 대한 interceptors 정의

Axios.interceptors.request.use(
  (config) => {
    console.log("=========== request starts ===========");
    console.log("config", config);
    console.log("=========== request ends ===========");
    return config;
  },
  (error) => {
    console.log("=========== request error starts ===========");
    console.log("error", error);
    console.log("=========== request error ends ===========");
    return Promise.reject(error);
  },
);

Axios.interceptors.response.use(
  (response) => {
    console.log("=========== response starts ===========");
    console.log("response", response);
    console.log("=========== response ends ===========");
    return response;
  },
  (error) => {
    {
      console.log("=========== response error starts ===========");
      console.log("error", error);
      console.log("=========== response error ends ===========");
      return Promise.reject(error);
    }
  },
);

// 공통적인 response data의 type을 정의
export interface IResponseData {
  success: boolean;
  data: any;
  message: string;
}

const fetchUtils = {
  get: async (url: string) => {
    try {
      const response = await Axios.get(url);
      return fetchUtils.handleResponse(response);
    } catch (err) {
      console.log(err);
      return {
        success: false,
        data: null,
        message: "오류가 발생했습니다.",
      };
    }
  },
  post: async (url: string, data: any) => {
    try {
      const response = await Axios.post(url, data);
      return fetchUtils.handleResponse(response);
    } catch (err) {
      console.log(err);
      return {
        success: false,
        data: null,
        message: "오류가 발생했습니다.",
      };
    }
  },
  patch: async (url: string, data: any) => {
    try {
      const response = await Axios.patch(url, data);
      return fetchUtils.handleResponse(response);
    } catch (err) {
      console.log(err);
      return {
        success: false,
        data: null,
        message: "오류가 발생했습니다.",
      };
    }
  },
  delete: async (url: string) => {
    try {
      const response = await Axios.delete(url);
      return fetchUtils.handleResponse(response);
    } catch (err) {
      console.log(err);
      return {
        success: false,
        data: null,
        message: "오류가 발생했습니다.",
      };
    }
  },

  // 중복되는 response handler 조건문 분리
  handleResponse: (response: AxiosResponse<any, any>) => {
    if (
      !response.data ||
      !response.data.resultModel ||
      response.data.resultModel.status !== "success"
    ) {
      return {
        success: false,
        data: null,
        message:
          (response.data.resultModel.message as string) ||
          "오류가 발생했습니다.",
      };
    } else {
      return {
        success: true,
        data: response.data,
        message: (response.data.resultModel.message as string) || "",
      };
    }
  },
};

export default fetchUtils;
```