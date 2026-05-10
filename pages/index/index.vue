<template>
  <view class="container">
    <view class="card">
      <image class="avatar" src="/static/avatar.png" mode="aspectFill"></image>
      <view class="name">{{ profile.name }}</view>
      <view class="title">{{ profile.title }}</view>
      
      <view class="info-section">
        <view class="info-item">
          <text class="label">公司：</text>
          <text class="value">{{ profile.company }}</text>
        </view>
        <view class="info-item">
          <text class="label">邮箱：</text>
          <text class="value">{{ profile.email }}</text>
        </view>
        <view class="info-item">
          <text class="label">电话：</text>
          <text class="value">{{ profile.phone }}</text>
        </view>
        <view class="info-item">
          <text class="label">地址：</text>
          <text class="value">{{ profile.address }}</text>
        </view>
      </view>
      
      <view class="bio-section">
        <view class="bio-label">个人简介</view>
        <view class="bio-content">{{ profile.bio }}</view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      profile: {
        name: '张三',
        title: '高级前端工程师',
        company: '某科技有限公司',
        email: 'zhangsan@example.com',
        phone: '138-0000-0000',
        address: '北京市朝阳区某街道123号',
        bio: '热爱技术，专注于前端开发，拥有5年以上的开发经验。熟悉Vue、React等主流框架，致力于打造优秀的用户体验。'
      }
    }
  }
}
</script>

<style>
.container {
  padding: 20px;
  min-height: 100vh;
  background-color: #f5f5f5;
}

.card {
  background-color: #ffffff;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.avatar {
  width: 120px;
  height: 120px;
  border-radius: 60px;
  display: block;
  margin: 0 auto 20px;
  background-color: #ccc;
}

.name {
  text-align: center;
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 10px;
}

.title {
  text-align: center;
  font-size: 16px;
  color: #666;
  margin-bottom: 30px;
}

.info-section {
  margin-bottom: 30px;
}

.info-item {
  display: flex;
  margin-bottom: 15px;
  font-size: 14px;
}

.label {
  width: 60px;
  color: #999;
}

.value {
  flex: 1;
  color: #333;
}

.bio-section {
  border-top: 1px solid #eee;
  padding-top: 20px;
}

.bio-label {
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 10px;
  color: #333;
}

.bio-content {
  font-size: 14px;
  color: #666;
  line-height: 1.6;
}
</style>
