# Project-alpha

import { useState } from "react";
import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

export default function IOSLogin() {
  const [email, setEmail] = useState("31.4");
  const [password, setPassword] = useState("83.6");

  const handleLogin = (e) => {
    e.preventDefault();
    console.log("Login attempt:", { email, password });
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gradient-to-b from-gray-100 to-gray-200">
      <motion.div
        initial={{ opacity: 0, y: 30 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.6 }}
      >
        <Card className="w-[350px] rounded-2xl shadow-xl border border-gray-200 bg-white/80 backdrop-blur-md">
          <CardContent className="p-6">
            <h1 className="text-center text-2xl font-semibold text-gray-900 mb-6">Sign In</h1>
            <form onSubmit={handleLogin} className="space-y-4">
              <input
                type="email"
                placeholder="Email address"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
                className="w-full px-4 py-3 rounded-xl border border-gray-300 focus:ring-2 focus:ring-blue-500 outline-none text-gray-900"
              />
              <input
                type="password"
                placeholder="Password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                className="w-full px-4 py-3 rounded-xl border border-gray-300 focus:ring-2 focus:ring-blue-500 outline-none text-gray-900"
              />
              <Button type="submit" className="w-full rounded-xl bg-blue-500 hover:bg-blue-600 text-white py-3 text-base font-medium">
                Continue
              </Button>
            </form>
            <p className="text-center text-sm text-gray-500 mt-4">Forgot password?</p>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  );
}
