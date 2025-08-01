<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ParkKing - Your Parking Marketplace</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .gradient-bg { background: linear-gradient(135deg, #000000 0%, #1a1a1a 50%, #000000 100%); }
        .card-hover { transition: transform 0.3s ease, box-shadow 0.3s ease; }
        .card-hover:hover { transform: translateY(-5px); box-shadow: 0 20px 40px rgba(0,0,0,0.1); }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Navigation -->
    <nav class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center">
                    <div class="text-2xl font-bold text-black">🅿️ ParkKing</div>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#how-it-works" class="text-gray-700 hover:text-yellow-600 transition-colors">How It Works</a>
                    <a href="#features" class="text-gray-700 hover:text-yellow-600 transition-colors">Features</a>
                    <a href="#pricing" class="text-gray-700 hover:text-yellow-600 transition-colors">Pricing</a>
                    <button class="bg-black text-white px-4 py-2 rounded-lg hover:bg-gray-800 transition-colors">Sign Up</button>
                </div>
                <div class="md:hidden">
                    <button class="text-gray-700">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="gradient-bg text-white py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center">
                <h1 class="text-4xl md:text-6xl font-bold mb-6">
                    The Smart Way to <span class="text-yellow-300">Park</span>
                </h1>
                <p class="text-xl md:text-2xl mb-8 text-gray-300 max-w-3xl mx-auto">
                    Rent out your unused parking space or find affordable parking anywhere. 
                    Join thousands of users making parking simple and profitable.
                </p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <button class="bg-yellow-500 text-black px-8 py-4 rounded-lg text-lg font-semibold hover:bg-yellow-400 transition-colors">
                        🔍 Find Parking
                    </button>
                    <button class="bg-transparent border-2 border-yellow-500 text-yellow-500 px-8 py-4 rounded-lg text-lg font-semibold hover:bg-yellow-500 hover:text-black transition-colors">
                        💰 Rent Your Space
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">How ParkKing Works</h2>
                <p class="text-xl text-gray-600">Simple steps to start parking smarter</p>
            </div>
            
            <div class="grid md:grid-cols-2 gap-16">
                <!-- For Parkers -->
                <div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-8 text-center">🔍 Looking for Parking?</h3>
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="bg-yellow-100 text-yellow-700 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4 mt-1">1</div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-2">Search Your Location</h4>
                                <p class="text-gray-600">Enter your destination and find available parking spaces nearby</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="bg-yellow-100 text-yellow-700 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4 mt-1">2</div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-2">Book & Pay</h4>
                                <p class="text-gray-600">Reserve your spot instantly and pay securely through the app</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="bg-yellow-100 text-yellow-700 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4 mt-1">3</div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-2">Park with Confidence</h4>
                                <p class="text-gray-600">Get directions and park in your guaranteed spot</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- For Space Owners -->
                <div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-8 text-center">💰 Have a Parking Space?</h3>
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="bg-yellow-100 text-yellow-700 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4 mt-1">1</div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-2">List Your Space</h4>
                                <p class="text-gray-600">Add photos and details of your parking space in minutes</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="bg-yellow-100 text-yellow-700 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4 mt-1">2</div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-2">Set Your Price</h4>
                                <p class="text-gray-600">Choose your hourly rate and availability schedule</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="bg-yellow-100 text-yellow-700 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4 mt-1">3</div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-2">Earn Money</h4>
                                <p class="text-gray-600">Get paid automatically when someone books your space</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features -->
    <section id="features" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Why Choose ParkKing?</h2>
                <p class="text-xl text-gray-600">Everything you need for hassle-free parking</p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-white p-8 rounded-xl shadow-sm card-hover">
                    <div class="text-4xl mb-4">⚡</div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-3">Instant Booking</h3>
                    <p class="text-gray-600">Book parking spaces instantly with real-time availability</p>
                </div>
                
                <div class="bg-white p-8 rounded-xl shadow-sm card-hover">
                    <div class="text-4xl mb-4">🔒</div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-3">Secure Payments</h3>
                    <p class="text-gray-600">Safe and secure payment processing with multiple payment options</p>
                </div>
                
                <div class="bg-white p-8 rounded-xl shadow-sm card-hover">
                    <div class="text-4xl mb-4">📱</div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-3">Mobile First</h3>
                    <p class="text-gray-600">Easy-to-use mobile app for booking and managing on the go</p>
                </div>
                
                <div class="bg-white p-8 rounded-xl shadow-sm card-hover">
                    <div class="text-4xl mb-4">🗺️</div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-3">Smart Navigation</h3>
                    <p class="text-gray-600">Get turn-by-turn directions to your reserved parking spot</p>
                </div>
                
                <div class="bg-white p-8 rounded-xl shadow-sm card-hover">
                    <div class="text-4xl mb-4">💬</div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-3">24/7 Support</h3>
                    <p class="text-gray-600">Round-the-clock customer support for any questions or issues</p>
                </div>
                
                <div class="bg-white p-8 rounded-xl shadow-sm card-hover">
                    <div class="text-4xl mb-4">⭐</div>
                    <h3 class="text-xl font-semibold text-gray-900 mb-3">Verified Reviews</h3>
                    <p class="text-gray-600">Read and leave reviews to ensure quality parking experiences</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="py-20 bg-black text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-8 text-center">
                <div>
                    <div class="text-4xl font-bold mb-2">50K+</div>
                    <div class="text-yellow-400">Active Users</div>
                </div>
                <div>
                    <div class="text-4xl font-bold mb-2">15K+</div>
                    <div class="text-yellow-400">Parking Spaces</div>
                </div>
                <div>
                    <div class="text-4xl font-bold mb-2">200+</div>
                    <div class="text-yellow-400">Cities</div>
                </div>
                <div>
                    <div class="text-4xl font-bold mb-2">4.8★</div>
                    <div class="text-yellow-400">User Rating</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing -->
    <section id="pricing" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Simple, Transparent Pricing</h2>
                <p class="text-xl text-gray-600">No hidden fees, just fair pricing for everyone</p>
            </div>
            
            <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <div class="bg-gray-50 p-8 rounded-xl">
                    <h3 class="text-2xl font-bold text-gray-900 mb-4">For Parkers</h3>
                    <div class="text-4xl font-bold text-yellow-600 mb-4">Free</div>
                    <p class="text-gray-600 mb-6">to download and use</p>
                    <ul class="space-y-3 text-gray-600">
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Search parking spaces</li>
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Instant booking</li>
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Secure payments</li>
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Navigation support</li>
                    </ul>
                    <p class="text-sm text-gray-500 mt-4">*Small booking fee applies per reservation</p>
                </div>
                
                <div class="bg-yellow-50 p-8 rounded-xl border-2 border-yellow-200">
                    <h3 class="text-2xl font-bold text-gray-900 mb-4">For Space Owners</h3>
                    <div class="text-4xl font-bold text-indigo-600 mb-4">15%</div>
                    <p class="text-gray-600 mb-6">commission per booking</p>
                    <ul class="space-y-3 text-gray-600">
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> List unlimited spaces</li>
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Set your own prices</li>
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Automatic payments</li>
                        <li class="flex items-center"><span class="text-green-500 mr-2">✓</span> Analytics dashboard</li>
                    </ul>
                    <p class="text-sm text-gray-500 mt-4">*Earn up to $200/month per space</p>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="py-20 gradient-bg text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-3xl md:text-4xl font-bold mb-6">Ready to Start Parking Smarter?</h2>
            <p class="text-xl text-indigo-100 mb-8">Join thousands of users who have already discovered the better way to park</p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <button class="bg-yellow-400 text-gray-900 px-8 py-4 rounded-lg text-lg font-semibold hover:bg-yellow-300 transition-colors">
                    Download App
                </button>
                <button class="bg-transparent border-2 border-white text-white px-8 py-4 rounded-lg text-lg font-semibold hover:bg-white hover:text-indigo-600 transition-colors">
                    Learn More
                </button>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-8">
                <div>
                    <div class="text-2xl font-bold mb-4">🅿️ ParkKing</div>
                    <p class="text-gray-400">Making parking simple, affordable, and profitable for everyone.</p>
                </div>
                <div>
                    <h4 class="font-semibold mb-4">Product</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">Find Parking</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Rent Your Space</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Mobile App</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-semibold mb-4">Company</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">About Us</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Careers</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Contact</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-semibold mb-4">Support</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">Help Center</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Privacy Policy</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Terms of Service</a></li>
                    </ul>
                </div>
            </div>
            <div class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400">
                <p>&copy; 2024 ParkKing. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Add click handlers for buttons
        document.querySelectorAll('button').forEach(button => {
            button.addEventListener('click', function() {
                const buttonText = this.textContent.trim();
                if (buttonText.includes('Find Parking') || buttonText.includes('Download App')) {
                    alert('🎉 Thanks for your interest! The ParkKing app would be available for download here.');
                } else if (buttonText.includes('Rent Your Space')) {
                    alert('💰 Great! You would be redirected to list your parking space and start earning.');
                } else if (buttonText.includes('Sign Up') || buttonText.includes('Learn More')) {
                    alert('📝 You would be taken to the sign-up page to create your ParkKing account.');
                }
            });
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9688649420c67d61',t:'MTc1NDA4MzM2Ny4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
