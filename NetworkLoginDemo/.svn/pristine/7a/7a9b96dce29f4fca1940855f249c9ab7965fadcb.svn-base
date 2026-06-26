package com.example.networklogindemo;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
import java.io.IOException;
import okhttp3.Call;
import okhttp3.Callback;
import okhttp3.FormBody;
import okhttp3.OkHttpClient;
import okhttp3.Request;
import okhttp3.Response;
import org.json.JSONObject;

public class MainActivity extends AppCompatActivity {

    private EditText etUsername, etPassword;
    private Button btnLogin;
    private TextView tvResult;
    private OkHttpClient client;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etUsername = findViewById(R.id.et_username);
        etPassword = findViewById(R.id.et_password);
        btnLogin = findViewById(R.id.btn_login);
        tvResult = findViewById(R.id.tv_result);

        client = new OkHttpClient();

        btnLogin.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String username = etUsername.getText().toString();
                String password = etPassword.getText().toString();
                loginWithHttp(username, password);
            }
        });
    }

    private void loginWithHttp(String username, String password) {
        tvResult.setText("正在登录...");
        btnLogin.setEnabled(false);

        // 使用免费的测试接口 https://httpbin.org/post
        FormBody formBody = new FormBody.Builder()
                .add("username", username)
                .add("password", password)
                .build();

        Request request = new Request.Builder()
                .url("https://httpbin.org/post")
                .post(formBody)
                .build();

        client.newCall(request).enqueue(new Callback() {
            @Override
            public void onFailure(Call call, IOException e) {
                runOnUiThread(() -> {
                    tvResult.setText("网络错误: " + e.getMessage());
                    btnLogin.setEnabled(true);
                });
            }

            @Override
            public void onResponse(Call call, Response response) throws IOException {
                String body = response.body().string();
                try {
                    JSONObject json = new JSONObject(body);
                    JSONObject form = json.getJSONObject("form");
                    String sentUsername = form.getString("username");
                    String sentPassword = form.getString("password");

                    runOnUiThread(() -> {
                        tvResult.setText(String.format(
                                "服务器收到请求:\n用户名: %s\n密码: %s\n\n服务器总是返回成功!",
                                sentUsername, sentPassword));
                        btnLogin.setEnabled(true);
                    });
                } catch (Exception e) {
                    runOnUiThread(() -> {
                        tvResult.setText("解析错误: " + e.getMessage());
                        btnLogin.setEnabled(true);
                    });
                }
            }
        });
    }
}